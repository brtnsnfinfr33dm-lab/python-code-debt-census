# What a dead-code scanner finds in 1.67 million lines of well-maintained Python

I built a static scanner that looks for five ordinary kinds of maintenance debt: duplicated function bodies, exceptions caught and discarded, private names that appear nowhere else, mutable default arguments, and docstrings longer than the function they describe.

Then I pointed it at eight libraries that are widely used and, by any reasonable standard, well maintained: click, black, Flask, requests, attrs, Jinja, tqdm and httpx. Nine hundred and twenty-two Python files, 207,941 lines.

It found 724 things. Here is the part that matters: almost none of them are bugs. That is the useful result, and it is the reason I do not sell scanner output.

## The first eight libraries

Roughly one candidate finding per 287 lines. If you believed all of them, every one of these projects would be in crisis. None of them are.

## Then I scaled it up to 1.66 million lines

Eight libraries is a sample, and a friendly one. So I ran the same scanner, unchanged, over twelve projects that between them are dependencies of most Python software written in the last decade: Django, SQLAlchemy, FastAPI, pytest, black, click, Jinja, attrs, Flask, httpx, requests and tqdm.

4,197 candidate findings in 1.66 million lines. One per 395 lines. Every one of these projects is in production, reviewed, and tested. If the number meant what it looks like it means, the entire Python ecosystem would be in crisis.

## The spread is the actual finding

Look at the last column. Django produces one finding per thousand lines. Flask produces six. Both are mature, both are heavily reviewed, both are used by millions. A metric that calls one project six times cleaner than the other is not measuring quality. It is measuring house style.

Django's low rate is not because Django is better code. It is because Django's style avoids the five shapes I look for: it uses explicit returns, it documents in prose rather than long docstrings, and its contributors have been told for fifteen years not to leave bare except: pass. Flask's high rate is not because Flask is worse. It is a small codebase where a handful of deliberate patterns cluster.

That is the whole honest case against selling raw finding counts. The number is a property of the codebase's conventions at least as much as its defects. Anyone quoting a total without a denominator and a comparison is selling you a number that means nothing.

## The largest number in the table is a documentation style

SQLAlchemy contributes 2,363 of the 4,197 findings, and 1,584 of those are docstring bloat. SQLAlchemy documents public API exhaustively, on purpose, because it is a library whose behaviour is hard to infer from a signature. My rule is "a docstring of six or more lines on a function whose body is shorter than the docstring". By that rule, good documentation is indistinguishable from bloat.

So the single biggest number in the corpus is an artifact of a documentation convention I happen to disagree with mechanically. That is not a finding about SQLAlchemy. It is a finding about me.

## Where the scanner is simply wrong

Take the most common hit in click, src/click/utils.py:41:

def safecall(func): """Wraps a function so that it swallows exceptions. :meta private: """ def wrapper(*args, **kwargs): try: return func(*args, **kwargs) except Exception: pass return None return update_wrapper(wrapper, func) An exception is caught and discarded. The scanner is right about that, and completely wrong about what it means. Swallowing the exception is the function's entire purpose, stated in its own docstring. There is nothing to fix.

This is the general shape of the problem. A scanner sees syntax. It cannot see intent, and intent is the only thing that decides whether a hit matters.

## Where the scanner is right but the finding is still worthless

In click, get_completion_args appears three times as a byte-for-byte identical body: shell_completion.py:431 in BashComplete, :453 in ZshComplete, and :525 in PowerShellComplete. (FishComplete at :479 differs — it reads COMP_CWORD differently and pops the partial word, which is exactly the kind of detail a naive deduplication would have destroyed.)

So: real duplication, correctly identified. Is it a defect? Ten lines, copied into three sibling classes that are already independent of each other. You could factor it into a mixin. You could also reasonably decide that three small shell-specific classes are allowed to be shell-specific. A patch here is a judgement call about a codebase's taste, not a bug fix.

## The measurement that actually changed my mind

black has 80 swallowed exceptions, the highest of the eight. That sounds alarming until you ask where they are:

- 15 in src/

- 65 in the test suite

In test code, catching an exception and moving on is frequently the point — you are asserting that something fails, or cleaning up after a deliberately broken input. The scanner counts a test fixture and a request handler as the same thing, because both are except blocks.

click is the mirror image: 13 of its 16 are in src/. That is a more interesting number, and it is the kind of number that only appears when you separate the two.

## What this means if you are buying an audit

For every hit you have to answer three questions that require reading the code around it:

- Is this deliberate? Does the docstring, the comment, or the surrounding design say "yes, I meant that"?

- Is it reachable? A private helper with one reference in the repository may be dispatched by a decorator, a framework hook, an entry point, or getattr. Deleting it on a scanner's word breaks things.

- Does it matter? Ten duplicated lines in three sibling classes is a taste question. An exception swallowed in a payment path is not.

That is the gap I sell into. The free scan tells you where to look. The paid audit opens the file, throws out the hits that turn out to be intentional, and hands back a patch that applies — plus, honestly, the list of what I rejected and why.

Try it on your own repository. The scanner is free, needs no account, and does not execute anything: it clones read-only at a single commit, parses the files, and deletes the clone.

Scan a public repo

Method: git clone --depth 1 of each repository's default branch on 9 December 2026, parsed with Python's ast module. "Duplicated" means two function bodies with identical ASTs after the docstring is removed. "Swallowed" means an except handler whose entire body is pass. Counts include test code and vendored files unless noted. Numbers above are reproducible by running the same scanner on the same commits.

---

## Scan your own repository

The same checks, run on a public GitHub repo, produce a free one-page report:

- Web scanner: <https://neeyau.app/scan.html>
- Full write-up: <https://neeyau.app/notes/code-debt-census.html>
- MCP tool for agents: `npx -y github:brtnsnfinfr33dm-lab/slopscan-mcp`

Scanner source (MIT): <https://github.com/brtnsnfinfr33dm-lab/slopscan>
