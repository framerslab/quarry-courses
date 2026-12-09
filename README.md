<p align="center">
  <a href="https://quarry.school"><img src="https://quarry.school/icon.svg" width="72" height="72" alt="Quarry School"></a>
</p>

<p align="center"><strong>Quarry School</strong> · Free online courses, one level deeper at a time</p>

<p align="center">
  <a href="https://quarry.school">quarry.school</a> ·
  <a href="https://quarry.school/courses/">Courses</a> ·
  <a href="https://quarry.school/mission/">Mission</a> ·
  <a href="https://openquarry.dev">OpenQuarry</a>
</p>

# Open source courses you can copy, change and share

These are Quarry School's courses as plain Markdown files. Read them here, download them, teach from them, translate them or build on them. The license is CC BY 4.0. You may use the lessons for any purpose, including commercial use, as long as you give credit.

You can also study the lessons at [Quarry School](https://quarry.school), where each one has drawings and practice. A sister repository, [Quarry Codex](https://github.com/framerslab/codex), keeps short notes in the same format.

## Courses

| Course | Units | Lessons | On Quarry School |
|---|---|---|---|
| [College Algebra](weaves/college-algebra/) | 18 | 99 | [Course page](https://quarry.school/courses/college-algebra/) |
| [Trigonometry](weaves/trigonometry/) | 6 | 41 | [Course page](https://quarry.school/courses/trigonometry/) |
| [Boxing](weaves/boxing/) | 15 | 91 | [Course page](https://quarry.school/courses/boxing/) |
| [Mixed martial arts (MMA)](weaves/mma/) | 6 | 36 | [Course page](https://quarry.school/courses/mma/) |
| [Programming in Python](weaves/programming-in-python/) | 12 | 60 | [Course page](https://quarry.school/courses/programming-in-python/) |
| [Computer Science Foundations](weaves/computer-science-foundations/) | 11 | 52 | [Course page](https://quarry.school/courses/computer-science-foundations/) |
| [Nutrition](weaves/nutrition/) | 24 | 120 | [Course page](https://quarry.school/courses/nutrition/) |

Each course folder holds its units, and each unit folder holds its lessons. [OpenQuarry](https://github.com/framerslab/openquarry) describes the format, and its `openquarry check` command reads a folder and reports any file that does not fit it.

## What is here

Each lesson is one Markdown file, called a thread, in the [OpenQuarry](https://github.com/framerslab/openquarry) format. A lesson holds its explanation, a drawing given as a caption, a description and drawing parameters, worked examples, and quick checks with their answers.

| Path | What it holds |
|---|---|
| `catalogue.yaml` | The courses in this repository and their subjects |
| `weaves/<course>/weave.yaml` | A course: its title, description and license |
| `weaves/<course>/<unit>/loom.yaml` | A unit of a course |
| `weaves/<course>/<unit>/overview.md` | The unit's story and the order of its lessons |
| `weaves/<course>/<unit>/<lesson>.md` | A lesson |
| `fabric.yaml` | The format's name and version |

## Download

Use **Code > Download ZIP** on GitHub, or clone the repository:

```
git clone https://github.com/framerslab/quarry-courses.git
```

To cite one exact version of a lesson, open its file on GitHub and press `y`. The address then names the commit and keeps pointing at the same words.

## Give credit

When you share a lesson or your own version of it:

1. Name Quarry School and Framers Lab, Inc.
2. Keep the copyright notice and link to this repository.
3. Link to the license: https://creativecommons.org/licenses/by/4.0/
4. Say if you changed the lesson.

A credit line to copy:

> "Lesson title", Quarry School, https://github.com/framerslab/quarry-courses. Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0, https://creativecommons.org/licenses/by/4.0/. Changes: what you changed, or none.

When you share a copy made before 1 December 2026, keep the credit and the notice that came with it.

Don't suggest that Quarry School or Framers Lab, Inc. endorses you or how you use the lessons. As long as you follow the license, the permission can't be taken back.

`NOTICE.md` has the full notice, the sources the lessons cite and what the license leaves out. `LICENSE` has the license's legal text.

## Found a mistake?

Write to team@quarry.school with the file's path and what is wrong. Questions about rights or privacy go to the same address. Pull requests and issues are closed for now, and `CONTRIBUTING.md` says what we can take today.

## How the lessons are made

Our team decides what to teach, which sources may be used and what a lesson must contain. Multiple AI models wrote and checked these lessons. Not every lesson has been read by a person, so compare anything that matters with your own course or textbook.

---

<p align="center">
  <a href="https://quarry.school"><img src="https://quarry.school/icon.svg" width="32" height="32" alt=""></a><br>
  <strong>Quarry School</strong> is made by <a href="https://github.com/framerslab">Framers Lab, Inc.</a>
</p>

<p align="center">
  <a href="https://quarry.school/courses/">Courses</a> ·
  <a href="https://quarry.school/mission/">Mission</a> ·
  <a href="https://quarry.school/faq/">FAQ</a> ·
  <a href="https://quarry.school/blog/">Blog</a> ·
  <a href="https://quarry.school/credits/">Credits</a> ·
  <a href="https://quarry.school/terms/">Terms</a> ·
  <a href="https://quarry.school/privacy/">Privacy</a>
</p>

<p align="center">Write to <a href="mailto:team@quarry.school">team@quarry.school</a> or use the <a href="https://quarry.school/contact/">contact page</a>.</p>
