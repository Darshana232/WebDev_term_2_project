# Web Development: Term 2 Project

This is your term project. You will complete two apps that we started in class, submit them through a GitHub pull request (PR), and explain your work in a viva after the winter vacation.

**The project carries 40% of your total weightage: 25% for your PR and 15% for the viva.**

**On this page:** [What to build](#what-to-build) · [How to submit](#how-to-submit) · [Evaluation](#evaluation) · [Viva](#viva) · [Rules](#rules) · [Common problems](#common-problems)

## What to build

Complete **both** projects using HTML, CSS and vanilla JavaScript. Continue from the starter code; do not rebuild the apps from scratch.

| Project | What you will do | Full brief | Starter code |
|---|---|---|---|
| **Task Management App** | Add 10 features, including validation, edit, delete, search, filters and Local Storage | [Read the brief](project-briefs/task-management.md) | [Open the code](starter-code/task-management-app) |
| **Type Master** | Fix the typing bugs, then add dynamic text, a timer, WPM, accuracy and reset | [Read the brief](project-briefs/type-master.md) | [Open the code](starter-code/type-master) |

Read the full brief before you write any code. It lists the exact behaviour I will check.

### Suggested order

**Task Management App:** do Tasks 1 to 4 first, then 7, 8 and 9, then search and filter (5 and 6), and finish with Local Storage (10). Search and filter are easier once the basic features work.

**Type Master:** fix the edge cases first, then generate the letters with JavaScript, then add the timer, stats and reset.

Bonus challenges are optional. You can get full marks without them, so finish the required work first.

## How to submit

You need [Git](https://git-scm.com/downloads), a GitHub account and a code editor. On Windows, run these commands in **Git Bash**.

Replace `your-github-username` with your own username everywhere.

### 1. Fork and clone

Click **Fork** at the top right of this page. This makes your own copy of the repo. Then clone **your fork**:

```bash
git clone https://github.com/your-github-username/WebDev_term_2_project.git
cd WebDev_term_2_project
```

### 2. Create a branch

```bash
git checkout -b term-project
```

### 3. Copy the starter code into your folder

```bash
cp -r starter-code submissions/your-github-username
```

You should now have this:

```text
submissions/
└── your-github-username/
    ├── task-management-app/
    └── type-master/
```

Do all your work here. Leave the original `starter-code` folder unchanged.

### 4. Build, test and commit

Open each `index.html` in your browser to run the app. Keep the console open (press F12) to see errors.

Commit each time you finish a task, not once at the end:

```bash
git add submissions/your-github-username
git commit -m "Task 1: Add project name validation"
```

### 5. Push to your fork

```bash
git push -u origin term-project
```

After the first time, `git push` is enough.

### 6. Raise the pull request

1. Open your fork on GitHub and click **Compare & pull request**.
2. Check that the base is `Darshana232/WebDev_term_2_project`, branch `main`, and the compare branch is your `term-project`.
3. Set the title to `[Term 2 Project] Your Name - Section`.
4. Fill in the template and add screenshots of both apps.
5. Open the **Files changed** tab and check that only your folder appears.
6. Click **Create pull request**.

### 7. Respond to the review

If I ask for changes, fix them on the same branch, commit and push. Your PR updates automatically, so **do not open a second one**. I will merge it once it is ready.

I will share the submission deadline and viva slots in our group.

## Evaluation

| Part | Weightage |
|---|---:|
| Pull request | 25% |
| Viva | 15% |
| **Total** | **40%** |

### Pull request: 25 marks

| What I check | Marks |
|---|---:|
| **Task Management App** | **12** |
| Task 1: Project name validation | 1 |
| Task 2: Ticket form validation | 1 |
| Task 3: Edit a ticket | 2 |
| Task 4: Delete a ticket | 1 |
| Task 5: Search tickets | 1 |
| Task 6: Filter by priority, working together with search | 1.5 |
| Task 7: Completed and pending status | 1 |
| Task 8: Rename a project | 1 |
| Task 9: Delete a project | 1 |
| Task 10: Local Storage | 1.5 |
| **Type Master** | **8** |
| Edge cases: Backspace, end of text and empty input | 3 |
| Dynamic words or sentences | 2 |
| Timer, WPM, accuracy and reset | 3 |
| **Code quality:** clear names, small functions, no repeated code, no console errors | **3** |
| **Git and PR:** regular commits with clear messages, correct folder, completed template | **2** |
| **Total** | **25** |

A partly working feature gets partial marks. If something is incomplete, submit it anyway and say so in your PR.

### Viva: 15 marks

| What I ask about | Marks |
|---|---:|
| Your PR: how your code works and why you wrote it that way | 6 |
| Your dashboard assignments | 4 |
| Concepts from the whole Term 2 syllabus | 5 |
| **Total** | **15** |

## Viva

The viva takes place **after the winter vacation**. Keep your PR and your dashboard assignments ready to open, and revise the code before you come.

### Topics to revise

The viva follows the Term 2 syllabus:

| Classes | Area | What to revise |
|---|---|---|
| 0 | **Functional programming** | Callbacks, higher-order functions, `map`, `filter`, `reduce` |
| 1 | **Introduction to DOM** | The DOM tree, selecting, creating, updating and removing elements |
| 2 | **Events and event handling** | `addEventListener`, the event object, `preventDefault`, input, keyboard, click and submit events |
| 3–7 | **DOM project and Build Day** | Task Management App: rendering from data, modals, forms, create/edit/delete, search and filter, Local Storage |
| 8 | **Event propagation** | Capturing, target and bubbling phases, `stopPropagation` |
| 9 | **Event delegation** | `event.target`, handling many or newly added elements with one listener, where it is useful |
| 10 | **Async programming: callbacks** | Synchronous and asynchronous code, timers, callback hell |
| 11 | **Async programming: promises** | Promise states, `then`, `catch`, `finally`, chaining |
| 12–13 | **Async programming: `async`/`await`** | `try`/`catch`, converting promise chains, predicting output order |
| 14 | **Real-time weather app** | Calling an API with `fetch`, reading JSON, showing loading and error states |

### Sample questions

**From your PR**

- What happens, step by step, when a user clicks **Save changes** on a ticket?
- How do search and the priority filter work together without changing the stored tickets?
- Why do you need to save the next ticket ID in Local Storage?
- How did you calculate WPM and accuracy?
- What goes wrong if you start a new timer without calling `clearInterval`?

**From your dashboard assignments**

- Pick one assignment and explain your approach.
- What would you improve if you did it again?

**From the syllabus**

- What is a higher-order function? Where did you use one in your project?
- What is the difference between event bubbling and capturing?
- What is event delegation? How could you use it for the Edit and Delete buttons on tickets?
- What is callback hell, and how do promises help?
- How is `async`/`await` related to promises, and how do you handle errors with it?
- In the weather app, what happens between searching for a city and seeing its weather? What if the request fails?

These are examples, not the full list.

## Rules

- **Submit your own work.** Everyone's PR is public, but do not copy from it. Discussing ideas is fine.
- **Understand every line you submit.** You will have to explain it in the viva, wherever you learned it from.
- **Only change files in your own folder.** Your PR cannot be merged if it edits other files.
- **Raise one PR** for both projects.
- **Keep private details out of the repo.** It is public, so do not add phone numbers, passwords or API keys.

## Common problems

| Problem | What to do |
|---|---|
| `Permission denied` or error `403` when pushing | You probably cloned this repo instead of your fork. Run `git remote set-url origin https://github.com/your-github-username/WebDev_term_2_project.git`, then push again. |
| My PR shows files outside my folder | Run `git fetch https://github.com/Darshana232/WebDev_term_2_project.git main`, then `git checkout FETCH_HEAD -- path/to/file` for each existing file you changed by mistake. Commit and push. |
| My folder is `submissions/your-github-username/starter-code/` | The folder already existed when you copied. Move the two project folders up one level and delete the empty `starter-code` folder. |
| My changes do not appear in the browser | Save the file and refresh. Check that you opened `index.html` from your own folder, not from `starter-code`. |
| Old data keeps appearing in the Task Management App | In the browser, open DevTools → **Application** → **Local Storage** and clear it. |

Still stuck? Ask in our group. Include a screenshot of the error and tell me what you have already tried.

All the best!

**Darshana** (TA)
