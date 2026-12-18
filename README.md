# RAIK183H Setup Guide

Everything you need to write, run, and turn in code for this course.

**Do [Part 1](#part-1--one-time-setup) once, ever.** After that, starting a lab
is a single command.

- [Part 1 — One-time setup](#part-1--one-time-setup)
- [Part 2 — Every lab](#part-2--every-lab)
- [Part 3 — When something goes wrong](#part-3--when-something-goes-wrong)

---

# Part 1 — One-time setup

## ✅ Step 1: Get Your Editor

**This course uses VS Code.** It is Microsoft's editor, it is free, and it is
what you will see in industry. Every course command and extension is set up for
it. No account is needed.

Wherever this guide says "your editor," it means VS Code.

### 1a. Install It

Download VS Code from [code.visualstudio.com](https://code.visualstudio.com), run
the installer, and open it once so it finishes setting itself up.

- **Mac**: open the downloaded file, then drag Visual Studio Code to your Applications folder
- **Windows**: double-click the installer and follow the wizard. Leave **"Add to PATH"** checked.

You do not need to pay for anything in this course.

### 1b. Make Sure VS Code Works From the Terminal — do not skip this

This is what lets the course tools open VS Code and install your extensions.
**Test it first.** Open a terminal and run:

```
code --version
```

**If you get a version number, you're done, so skip to 1c.**

If you get "command not found" or "not recognized":

**On Mac**: you have to turn it on. Open VS Code, press `Cmd + Shift + P`, type
`shell command`, and run **Shell Command: Install 'code' command in PATH**.
Then close your terminal, open a new one, and test again.

**On Windows**: the installer already did this for you, so you almost
certainly just need a **brand-new terminal window** (a window opened before you
installed VS Code won't know about it). Test again in the new window.

> Still not found on Windows after reopening? Re-run the VS Code installer and
> make sure **"Add to PATH"** is checked. There is no command-palette option for
> this on Windows — that one is Mac-only.

### 1c. Install the Course Extensions

Four extensions. **`gh lab` installs all four for you the first time you start a
lab**, so you can skip this — but only if you did **1b**, because that's how it
talks to VS Code. Doing it now means one less thing failing in class.

| Extension | Search for | ID |
|---|---|---|
| Java language support | **Language Support for Java(TM) by Red Hat** | `redhat.java` |
| SpecStory | **SpecStory** | `specstory.specstory-vscode` |
| Local History | **Local History** | `xyz.local-history` |
| Checkstyle (our style checker) | **Checkstyle for Java** | `shengchen.vscode-checkstyle` |

**To install by hand:** click the Extensions icon in the left sidebar (four
squares), search the name above, click **Install**.

> **Checkstyle** is in the VS Code marketplace like any other extension: search
> **Checkstyle for Java** and install it. (`gh lab` can also install it from the
> file [`CheckstyleForJava.vsix`](CheckstyleForJava.vsix) in this repository.)

If VS Code offers **Extension Pack for Java** it's fine to take it, but the Red
Hat one above is the piece that actually matters.

After installing, VS Code may pop up asking to install additional Java
tools — click **Install** and let it finish.

---

### 1d. Point Checkstyle at Our Rules — do not skip this

Installing Checkstyle isn't enough. Out of the box it doesn't know *whose*
style rules to check, so it sits there quietly and never says anything. You
have to hand it our rules once.

**This is what puts the yellow squiggly lines under your code**, and those
squiggles are the same style points your homework is graded on. If you aren't
seeing them, this step is why.

1. Open the Extensions panel (`Ctrl`/`Cmd` + `Shift` + `X`)
2. Find **Checkstyle for Java**, click the **cog** ⚙️ next to it, then click
   **Settings**
3. Find the box labelled **Java › Checkstyle: Configuration**
4. Paste this link into it:

```
https://raw.githubusercontent.com/raik183h-master/RAIK-Style-Guide/refs/heads/main/raik-style.xml
```

There's no save button — the box saves as you type it. Close the Settings tab.

**Check that it worked:** open any `.java` file that has code in it. Within a
few seconds you should see yellow squiggly lines, and the **Problems** panel
(`Ctrl`/`Cmd` + `Shift` + `M`) should list style warnings. A brand-new empty
file won't show anything, so use a file you've actually written in.

> **Nothing appeared?** You need to be on the internet the first time, because
> that link is downloaded, not stored on your computer. Check that
> **Java › Checkstyle: Autocheck** is ticked in that same settings screen, then
> close and reopen your editor.

> **A word about what it flags.** Checkstyle is picky on purpose — it will
> complain about missing Javadoc comments and about "magic numbers" long before
> your code is wrong. A squiggle is a suggestion to look, not an error. Your
> code still runs.

---

## ✅ Step 2: Install Java (Required!)

Before you can run your Java program, you need to install Java on your computer. Don't worry - it's free and easy!

### 2a. Download Java Development Kit (JDK)

1. Go to [https://adoptium.net](https://adoptium.net)
2. The site should detect your operating system automatically
3. Download the **LTS** version it recommends

### 2b. Install Java

**Mac:**

- Open the downloaded `.pkg` file
- Follow the installation wizard
- Click "Install" when prompted

**Windows:**

- Open the downloaded `.msi` file
- Click "Next" through the installation
- Click "Install" when ready

> ⚠️ **Windows:** if the installer offers a checkbox like **"Set JAVA_HOME
> variable"** or **"Add to PATH"**, turn it on. If you miss it, Java installs
> but your terminal can't find it — see
> [Fixing your PATH](#fixing-your-path).

### 2c. Verify Java is Installed

1. Open **Terminal** (Mac) or **PowerShell** (Windows — you don't have Git Bash yet, that comes in Step 3)
2. Type `java -version` and press Enter
3. You should see a few lines starting with something like `openjdk 25.0.1` - the exact version number will depend on whichever LTS release is current when you download it. **Any version number means Java is working!**

If instead you see "command not found" or "not recognized", Java didn't install
correctly — go back to 2b or see [Fixing your PATH](#fixing-your-path).

---

## ✅ Step 3: Install Git and the Course Tools

Your labs live on GitHub. These four things get them onto your computer.

### 3a. Install Git

**Mac** — open **Terminal** (`Cmd + Space`, type `Terminal`) and run:

```
git --version
```

If you see a version number, you already have it. If a box offers to install
"command line developer tools", click **Install** and wait.

**Windows** — download from
[git-scm.com/downloads](https://git-scm.com/downloads) and run the installer.
**Accept every default.** This also installs **Git Bash**, which is the terminal
you'll use for the rest of this guide.

### 3b. Install the GitHub CLI

**Mac** — you install this with Homebrew. Check whether you already have it:

```
brew --version
```

**If that printed a version**, you're set — just run:

```
brew install gh
```

**If it said "command not found"**, install Homebrew first. Paste this whole
line into Terminal:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Three things to expect, so none of them alarm you:

1. It explains what it will do and waits for you to press **Enter**.
2. It asks for your **Mac login password**. Typing shows nothing — no dots, no
   stars. That's normal. Type it and press Enter.
3. It may spend several minutes installing Apple's command line tools first.

**When it finishes, two things you must not skip:**

**1. Run the "Next steps" commands it prints.** The installer ends with a short
   **"Next steps"** section containing one or two commands. Copy and run them.
   That is what makes `brew` work in your terminal — especially on Apple Silicon
   Macs, where nothing works until you do.

**2. Close your terminal window and open a brand-new one.**

> ⚠️ **A terminal that was already open will still say `brew: command not
> found`.** It doesn't matter that you just installed it — a terminal only
> learns about new programs when it starts up. Quit the window entirely and
> open a fresh one. If you're using the terminal inside VS Code,
> **quit the whole app** and reopen it.

Check it worked in the new window:

```
brew --version
```

A version number means you're good. Then:

```
brew install gh
```

Still `command not found`? See
[`brew` itself isn't found](#fixing-your-path).

> **Why not just download an installer?** GitHub does publish a `.pkg` for Mac,
> but it isn't signed, so macOS refuses to open it — you'd get "cannot be
> opened because it is from an unidentified developer." Homebrew is the
> supported path on Mac.

**Windows** — in **PowerShell**:

```
winget install --id GitHub.cli -e --source winget
```

`winget` not recognized? Grab the installer from
[cli.github.com](https://cli.github.com) instead.

> ⚠️ **Close every terminal window and open a new one after installing.** A
> window that was already open won't find the new command. This is the single
> most common reason "it doesn't work."

### 3c. Install the Course Commands

In **Terminal** (Mac) or **Git Bash** (Windows), run all three:

```
gh extension install foundation50/gh-student
gh extension install raik183h-labs/gh-lab
gh extension install raik183h-labs/gh-homework
```

| This one | Gives you |
|---|---|
| `gh-student` | `gh student` — the classroom tool the next step uses to sign you in |
| `gh-lab` | `gh lab` — starts a lab |
| `gh-homework` | `gh homework` — starts a homework |

**Install `gh-student` first.** The next step runs `gh student login`, and
without it you'll get `unknown command "student" for "gh"`.

### 3d. Sign In to GitHub

> **You need a GitHub account first.** If you don't have one, make it now at
> [github.com/signup](https://github.com/signup) — it's free. Use whatever
> username you like, but **send it to your instructor on Slack**, because your
> invitation to the course organization goes to that username.

```
gh student login
```

It asks you four things. Answer them exactly like this:

| It asks | Choose |
|---|---|
| Where do you use GitHub? | **GitHub.com** |
| Preferred protocol for Git operations? | **HTTPS** |
| Authenticate Git with your GitHub credentials? | **Yes** |
| How would you like to authenticate? | **Login with a web browser** |

Then copy the code it shows, press Enter, and approve it in the browser.

> ⚠️ **Pick HTTPS, not SSH.** SSH is the other option on that menu and it looks
> equally reasonable. It isn't — SSH needs a key you haven't created, so
> downloading a lab fails with `Permission denied (publickey)` and nothing you
> do in your editor will fix it. Picked SSH already? See
> [I picked SSH by mistake](#permission-denied-publickey--i-picked-ssh-by-mistake).

> ⚠️ **Use `gh student login`, not `gh auth login`.** They look
> interchangeable and they are not. Plain `gh auth login` grants fewer
> permissions than the classroom needs, and you won't find out until it fails
> to start a lab. If you already ran `gh auth login`, just run
> `gh student login` now — it fixes it.

This also lets your editor push your work without ever asking for a password.

### 3e. Accept Your GitHub Invitation

Check your **email** (including spam) for an invitation to the course GitHub
organization and accept it. If you never got one, message your instructor your
**GitHub username** on Slack.

---

### 3f. Where Your Course Work Lives

You don't have to make a folder or run anything. The course tools put your work
in the same place on everyone's computer:

- Labs go in `~/RAIK183H/Labs/`
- Homework goes in `~/RAIK183H/Homework/`

(`~` means your home folder. On a Mac that is `/Users/YOURNAME`, and on Windows
it is `C:\Users\YOURNAME`.) The folders are created the first time you need
them, and you can run `gh lab clone` from any folder your terminal is in.

**Everything in one window.** After the first download, the `Labs` folder gets a
file called `RAIK183H.code-workspace`, and VS Code opens *that* instead of a
single assignment. All your labs show up together in one window, so you're not
hunting through five windows to find the right one. Open it any time with
**File → Open Workspace from File**.

**Want them somewhere else?** `cd` into the folder you'd rather use and run
`gh lab --here` (or `gh homework --here`). That is the only reason to run it.

To check it later, run `gh lab --check` and look at the **course folder** line.

---

## ✅ Step 4: Check That It All Worked

```
gh lab --check
```

Everything should be green — including a line for each of the four course
extensions. Anything red tells you what to fix, and
[Part 3](#part-3--when-something-goes-wrong) covers each one.

> If this says `unknown command: lab`, close your terminal, open a new one, and
> try again. That fixes it most of the time.

**You're done with setup.** You never have to do Part 1 again.

---

# Part 2 — Every lab

## ✅ Step 5: Get Your Lab or Homework

Labs are done in **pairs or trios**, and each team shares **one** repository.
Homework you do on your own.

**Homework is individual. Labs are done in teams.** Both start with one
command; the lab command also handles your partner.

> ### 🛑 Do not accept a lab on the GitHub website
>
> Use the `gh lab` command below — nothing else. It puts your whole team in
> **one** repository, which is the only thing that gets graded.
>
> If you accept the lab through the GitHub website instead, you each get your
> own disconnected copy, and only one of them counts. There is no way to merge
> them afterward.
>
> You do **not** have to decide who goes first. Run the command whenever you're
> ready — it sorts itself out.

### 5a. Homework — One Command

In **Terminal** (Mac) or **Git Bash** (Windows), run
the homework name your instructor posted. Replace `homework-N` below with
that name — `homework-N` is a placeholder, not a real assignment:

```
gh homework clone homework-N
```

Homework is **individual work**, so it won't ask about a partner. It sets up
your repository, downloads it into `~/RAIK183H/Homework/`, and opens it in VS
Code. It prints the `git clone` command it runs, so you can see that this is
ordinary git underneath. Skip to
[Step 6](#-step-6-write-and-run-your-code).

### 5b. Labs — One Command

In **Terminal** (Mac) or **Git Bash** (Windows), run the
lab name your instructor posted. Replace `lab-NAME` below with that name
— `lab-NAME` is a placeholder, not a real lab:

```
gh lab clone lab-NAME
```

It will ask:

```
Partner's GitHub username (press Enter if working alone):
```

Type your partner's **GitHub username** — not their real name. That's the only
question. It then sets everything up, downloads the lab into `~/RAIK183H/Labs/`,
and opens it in VS Code.

> **`gh lab accept lab-NAME`** still works. `accept` is the old name for `clone`.

**The first time you run it, it also installs the course extensions** —
SpecStory, Local History, Java language support, and our Checkstyle linter. That
takes an extra minute once and never again.

### 5c. It Doesn't Matter Who Runs It First

Whoever gets there first creates the team's repo. The other one joins it
automatically — no waiting, no clicking, no deciding in advance.

- **Partner already started?** Yours joins their repo.
- **You start first?** Yours creates it and adds them.
- **Both at the exact same moment?** It sorts itself out: whichever repo was
  created first is the one you'll both end up in. You might see a note that it
  switched you over. Nothing is lost — this happens before you've written any
  code.

You never have to visit GitHub or click a notification.

**If your partner isn't here**, press Enter at the partner question and work
alone for now. Tell your instructor so they can sort out the pairing.

**Safe to re-run any time.** If you close the terminal, get lost, or want to
pick your work back up the next day, run the same command again.

### 5d. If It Didn't Open Automatically

`gh lab` prints the folder path instead. Open that folder in VS Code by hand
(**File → Open Folder**). Your work is already downloaded; nothing is lost.

To fix it for next time, do [Step 1b](#1b-make-sure-vs-code-works-from-the-terminal--do-not-skip-this).

---

## ✅ Step 6: Write and Run Your Code

Your lab repository already contains a `README.md` telling you what to build,
and the course AI rules. Read the README first.

### 6a. Run Your Program

1. Look for a small "Run" button (▶️) above your code or in the top-right corner
2. Click on it, or press `F5`
3. Your editor will compile and run your Java program automatically

**What happens:** The Java extension will compile your code and show the output!

**If the play button doesn't work:**

1. **Check the bottom status bar** - Look for any error messages in red
2. **Try restarting your editor** - Close and reopen it completely
3. **Check Java installation** - Make sure Java is properly installed (Step 2)
4. **Verify file extension** - Your file must end with `.java`
5. **Ask for help** - If nothing works, raise your hand and ask your instructor!

**Alternative way to run:** right-click anywhere in your `.java` file, look for
"Run Java" in the context menu, and click it.

### 6b. See Your Results

If everything works correctly, you should see:

- A new panel at the bottom called "Output" or "Terminal"
- Your program's output displayed (after a complicated-looking command)

---

## ✅ Step 7: Use the AI to Learn

### 7a. The Course AI Rules

Your lab repository ships with the course AI rules already in it, in a file
called `AGENTS.md`, so the assistant knows to teach you rather than hand you
finished code. You don't have to set anything up. `AGENTS.md` is a shared
standard that most AI coding tools understand, and this repository has the
canonical copy: [`AGENTS.md`](AGENTS.md).

If your AI tool doesn't seem to follow the rules, tell your instructor.

**What the course settings do.** Each lab folder has a `.vscode/settings.json` that `gh lab clone` writes and
repairs for you. It only applies inside that lab, never to the rest of VS Code.
Among other things it turns on **autosave** (your work saves a moment after you
stop typing, and Local History keeps every version) and turns off **inline AI
suggestions**, the gray "ghost text" that finishes your line before you've
thought it. You can still ask the AI chat questions. Don't edit that file by
hand: it gets put back the next time you run `gh lab clone`.

### 7b. Open the AI Chat Panel

1. Look for the AI Chat icon on the left sidebar (looks like a chat bubble or message icon)
2. Click on it to open the AI chat panel
3. You should see a chat interface where you can talk to the AI

### 7c. Ask the AI for Help

**What to expect:** The AI will:

- Explain programming concepts in simple terms
- Give you small examples to understand
- Guide you through learning one concept at a time
- Ask you to explain what you understand before moving forward

**For beginners:** Don't ask for complete solutions! Ask for explanations of concepts first.

1. **Start small** - "How do I make my program print my name?"
2. **Ask for small examples** - "Can you show me a simple example of this?"
3. **Explain back** - Tell the AI what you think you understand
4. **Build gradually** - Add one feature at a time

**Remember:** It's okay to not know everything! The AI is here to teach you step by step.

**Check that it's working:** ask the AI `"What rules are you following for this
project?"` It should mention the CS1 tutor rules — things like the Comprehension
Gate, or not giving full solutions. If it doesn't, tell your instructor.

**Remember:** AI, like any other LLM, can make mistakes. Double check its work, and
chat with a TA in the case of ambiguity or if the AI is being unhelpful

---

## ✅ Step 8: Turn It In

Write your code as usual. To turn in your work:

1. Click the **Source Control** icon in the left sidebar (the branching-path icon)
2. Type a short message describing what you did — e.g. `finished part 1`
3. Click **✓ Commit**
4. Click **Sync Changes** (or **Push**)

**Pushing is turning it in.** There is no separate submit button, no screenshot,
and no upload. You can push as many times as you like — we look at your most
recent work.

**Everyone on the team gets the same grade**, based on the team repository. It
doesn't matter whose computer the code was pushed from.

**How to know it worked:** open the repository on github.com and check that your
latest changes are there.

---

## ✅ Step 9: Working Together Without Stepping on Each Other

Since you share one repository, get in the habit of:

1. **Pull before you start.** In the Source Control panel, click the `…`
   menu → **Pull**. This grabs your teammate's latest work.
2. **Push when you stop.** Don't sit on finished work — your teammate can't see
   it until you push.

If your editor warns about a conflict, don't panic and don't force anything — grab a
TA. Conflicts are normal and quick to fix once you've seen one.

> **Easiest way to avoid conflicts entirely:** work together on one screen, or
> agree on who is editing which file before you split up.

---

# Part 3 — When something goes wrong

**Start here, every time:**

```
gh lab --check
```

(`gh homework --check` does the same thing.) This prints your setup and marks
anything broken in red. If you're asking a TA
for help, run this first and show them the output — it answers most of the
questions they'd otherwise have to ask you.

---

## "command not found" / "'gh' is not recognized"

This is the **single most common problem**, and it almost never means the
install failed. It means your terminal doesn't know where to look yet.

**Try this first, and it fixes it most of the time:**

> **Close every terminal window and open a new one.** Not a new tab — a whole
> new window. A terminal only learns about newly-installed programs when it
> starts up.

If you have VS Code open, **quit and reopen the whole app** too. Its
built-in terminal inherited the old settings when the app launched.

Still not found? Then it really isn't on your PATH — see the next section.

---

## `brew: command not found` right after installing Homebrew

Almost always one of two things, in this order:

**1. You're in the same terminal window you installed from.** Quit it entirely
and open a new one — a terminal only learns about new programs when it starts.
Using the terminal inside VS Code? Quit the whole app and reopen it.

**2. You skipped the "Next steps" the installer printed.** On Apple Silicon
Macs, Homebrew installs somewhere your shell doesn't look by default, and those
commands are what fix it. Scroll back up in your terminal and run them, or just
run this and open a new window:

```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
```

---

## Homebrew asked for a password / seems stuck

That's expected. The Homebrew installer needs your **Mac login password**, and
**typing shows nothing at all** — no dots, no stars. Type it and press Enter.

If it seems frozen, it's most likely downloading Apple's command line tools,
which can take several minutes on class wifi. Let it run.

When it's done, run the **"Next steps"** commands it prints. Then open a new
terminal and check with `brew --version`. Still not found? See
[Fixing your PATH](#fixing-your-path).

---

## Fixing your PATH

Your PATH is the list of folders your computer searches when you type a command.
If a program isn't in one of those folders, your terminal says "not found" even
though the program is sitting right there on your disk.

**First, see what your computer thinks:**

| Where you are | Command |
|---|---|
| Mac Terminal | `echo $PATH` |
| Windows **Git Bash** | `echo $PATH` |
| Windows **PowerShell** | `$env:PATH -split ';'` |
| Windows **Command Prompt** | `echo %PATH%` |

And to find out whether a program exists at all:

| | Mac / Git Bash | PowerShell |
|---|---|---|
| Where is it? | `which gh` | `where.exe gh` |

**Windows — adding a folder to your PATH**

1. Find the program's folder in File Explorer. For Java this is the **`bin`**
   folder inside the JDK — go **all the way into `bin`**, not the folder above
   it. That is the mistake people make.
2. Click the address bar and copy the full path.
3. Press the **Windows key**, type `environment variables`, and open **Edit the
   system environment variables**.
4. Click **Environment Variables…**
5. Under **System variables**, select **Path**, click **Edit**, then **New**,
   and paste.
6. **OK** out of all three windows.
7. **Open a brand-new terminal window** and try again.
8. Still nothing? **Restart your computer.** Windows sometimes won't pick up
   the change until it does. This is annoying and it is not your fault.

**Mac — `brew` itself isn't found**

On Apple Silicon Macs Homebrew installs to a folder that isn't searched by
default. Run:

```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
```

Then close the terminal, open a new one, and try `brew --version` again.

---

## Windows blocked `gh-student` / "application control policy"

Some managed or locked-down Windows machines refuse to run `gh-student`,
because it's an unsigned program downloaded from the internet. You may see
"blocked by your system administrator," an application control policy message,
or Smart App Control stepping in. Retrying won't help.

**You can still sign in.** `gh student login` is only a shortcut for a normal
`gh auth login` with extra permissions, and `gh` itself is signed and works
fine. Run this instead:

```
gh auth login -s admin:org,read:org,repo,workflow
```

Answer exactly as in [Step 3d](#3d-sign-in-to-github) — **GitHub.com**,
**HTTPS**, **Yes**, **Login with a web browser**.

**To get a lab**, ask your partner to run the `gh lab` command and give them
your GitHub username. Then open
[github.com/notifications](https://github.com/notifications), accept the
repository invitation, and clone it in your editor:
`Ctrl + Shift + P` → **Git: Clone** → paste the repository URL.

Everything after that — editing, committing, pushing — is ordinary Git and
works normally.

**Tell your instructor**, and screenshot the exact message. If it's a
school-managed laptop, IT has to allow the program; if it's Smart App Control on
your own machine, there are other options. Homework is individual, so you'll
need a different arrangement for that — your instructor will sort it out.

---

## `unknown command "student" for "gh"`

The classroom tool isn't installed. Run:

```
gh extension install foundation50/gh-student
```

Then try `gh student login` again.

---

## `gh lab` or `gh homework` isn't a thing / "unknown command"

The extension didn't install. Run all three:

```
gh extension install foundation50/gh-student
gh extension install raik183h-labs/gh-lab
gh extension install raik183h-labs/gh-homework
```

If that errors, run `gh auth status` — you have to be signed in first.

---

## Windows: which terminal do I run these in?

**Git Bash.** Search your Start menu for it. `gh lab` and `gh homework` are
Bash programs and will not run correctly in PowerShell or Command Prompt.

Use PowerShell only for the one `winget install` line in the setup steps.

---

## "Couldn't start '<lab>'. Have you accepted your invitation to github.com/…"

You're not in the course GitHub organization yet.

1. Check your **email** (including spam) for an invitation to the organization
   and accept it.
2. No invitation? Message your instructor your **GitHub username** on Slack.
   A few people never submitted theirs.
3. Already accepted it? Visit the organization named in the error message
   (`github.com/...`) while signed in and confirm you can see it. If you're signed into a *different* GitHub
   account in your browser than the one `gh` is using, that will do it —
   compare `gh api user --jq .login` against the account shown on github.com.

---

## "There's no GitHub user called 'Alex Kim'"

The command wants your partner's **GitHub username** — the short one from their
profile URL, like `akim42`. Not their real name, not their email, not their
NUID. Have them read it off their own GitHub page.

Typing `@akim42` or pasting `github.com/akim42` is fine — those get cleaned up.

---

## "No invitation from <partner> yet"

Your partner started the repo but the invite hasn't reached you yet. Wait about
ten seconds and run the same command again. If it still fails after two tries,
have your partner run their command again — that re-sends it.

---

## "You and <partner> started at the same moment"

Nothing is wrong. You both ran the command in the same breath, so two repos got
created. The command picked the one that was created first and moved you into
it, before either of you wrote any code.

Keep working. Your instructor deletes the leftover empty one.

---

## It didn't open my editor

`gh lab` prints the folder path instead. Open that folder yourself:
**File → Open Folder**. Your work is already downloaded — nothing is lost.

To fix it permanently, do [Step 1b](#1b-make-sure-vs-code-works-from-the-terminal--do-not-skip-this).
Then close and reopen your terminal. `code --version`
should now answer.

---

## Sign-in problems

`gh student login` → **GitHub.com** → **HTTPS** → **Login with a web browser**.
Copy the code, press Enter, paste it in the browser. (Use `gh student login`,
not `gh auth login` — see below.)

If sign-in keeps failing with a vague server error, it is usually a **wrong
password**, not a broken server — the error message lies. Don't keep retrying:
after enough attempts you'll get temporarily locked out, and then you have to
wait it out before you can even reset it. Reset the password instead.

To start completely over: `gh auth logout`, then `gh student login`.

---

## Java: "java is not recognized" or the wrong version

`gh lab` doesn't need Java, but your lab code does. Check with:

```
java -version
```

If that fails, the JDK either isn't installed or its `bin` folder isn't on your
PATH — see [Fixing your PATH](#fixing-your-path), and note that you must add the path all
the way down to `bin`.

---

## My editor says it can't push / asks for a password

You signed into `gh` but not into Git itself. Run:

```
gh auth setup-git
```

Then try the push again.

---

## "Updates were rejected" when pushing

Your partner pushed something you don't have yet. In the Source Control
panel, click the `…` menu → **Pull**, then push again.

If it reports a **conflict**, stop and get a TA. Don't force anything and
don't delete the folder — conflicts are normal and take about two minutes to
fix with someone who's seen one.

---

## I think I broke it / I want to start clean

Your work lives on GitHub once you've pushed, so this is safe **if you've
pushed**:

```
gh lab lab-NAME
```

Run it from a different folder and it will download a fresh copy. If you have
unpushed work you care about, get a TA before deleting anything.

---

## "permissions incomplete" / it won't start a lab

Run:

```
gh student login
```

`gh auth login` on its own doesn't request everything the classroom needs, so
if you signed in that way, starting a lab fails. `gh student login` is the same
browser flow with the right permissions — you only ever do it once.

You do **not** need this to *join* a lab your partner already started. It's only
required by whoever starts it.

---

## The course extensions didn't install

`gh lab` installs SpecStory, Local History, Red Hat's Java support, and our
Checkstyle linter the first time you run it. If it couldn't:

**Most likely cause:** there's no `code` command on your PATH, so
`gh lab` can't talk to VS Code. Test with `code --version`; if that fails, go back and do
[Step 1b](#1b-make-sure-vs-code-works-from-the-terminal--do-not-skip-this),
then close and reopen your terminal and run `gh lab` again.

**To install them by hand instead** — Extensions icon in the left sidebar, then
search for and install:

- `SpecStory`
- `Local History`
- `Language Support for Java(TM) by Red Hat`

**Checkstyle** is in the VS Code marketplace, so search **Checkstyle for Java**
in the Extensions panel and install it like any other extension. If you'd rather
use the file, download [`CheckstyleForJava.vsix`](CheckstyleForJava.vsix) from
this repository, then Extensions panel → **`...`** menu → **Install from
VSIX…**.

**Installing it is only half the job.** Once Checkstyle is in, you still have to
point it at our rules or it stays silent — see
[Step 1d](#1d-point-checkstyle-at-our-rules--do-not-skip-this).

---

## I don't see the yellow squiggly lines

The style checker is installed but hasn't been told which rules to use, so it
never says anything. This is the single most common cause, and it's a one-time
fix: do [Step 1d](#1d-point-checkstyle-at-our-rules--do-not-skip-this).

If you've already done that and still see nothing:

- **Are you looking at a file with code in it?** An empty file has nothing to
  complain about.
- **Are you online?** The rules are downloaded from a link the first time.
- **Is autocheck on?** Extensions → **Checkstyle for Java** → cog ⚙️ →
  **Settings** → tick **Java › Checkstyle: Autocheck**.
- **Restart your editor.** Checkstyle only reads the settings when it starts.

Still nothing? Open the **Problems** panel (`Ctrl`/`Cmd` + `Shift` + `M`) — the
warnings may be listed there even when the squiggles aren't drawing. If that's
empty too, bring it to a TA.

---

## No Run button on my Java file

The Java extension isn't installed or Java itself isn't set up. Check
`java -version` first (see above), then confirm **Language Support for Java** is
in your Extensions list. Your file also has to end in `.java`.

---

## `Permission denied (publickey)` / I picked SSH by mistake

At sign-in you chose **SSH** where the guide said HTTPS. SSH needs a key pair
you've never made, so Git can't authenticate and downloading a lab fails.

Fix it in one command:

```
gh config set git_protocol https -h github.com
```

Then delete the lab folder if one was half-created, and run your `gh lab`
command again. Nothing is lost — this fails before any of your work exists.

To confirm it took, `gh lab --check` shows the protocol.

---

## Git or the GitHub CLI won't install

Two different symptoms, both on Windows, usually the same underlying cause.

**"Another installation is already in progress. Try again later."** Something
else is holding Windows' installer lock — almost always Windows Update or the
Microsoft Store updating in the background.

1. Wait five minutes and try again.
2. Settings → Windows Update, let anything pending finish, then **restart**.
   The restart releases the lock unconditionally, and it's the reliable fix.
3. Still stuck? Use the standalone installer from
   [git-scm.com/download/win](https://git-scm.com/download/win) instead of
   winget — it doesn't use the same lock.

Do **not** kill `msiexec.exe` in Task Manager. It's the popular advice online,
and it can leave a half-finished install that's worse than what you started
with.

**The download just stalls and never finishes.** The GitHub CLI is only about
14 MB, so this is never about it being a big file. Something is interrupting
the download — usually campus wifi filtering or security software scanning it.

1. Restart the computer first.
2. Turn on your phone's hotspot and try the download again. If it finishes in
   seconds, the network was the problem.
3. Check that you actually have free disk space — installs stall instead of
   failing when the drive is full.

If none of that works, skip the installers entirely — see the next section.

---

## Windows: installing without an installer

If installers won't run, stall, or get blocked by your school's security
software, both tools have versions that need **no installer and no admin
rights**. This also works when
[application control](#windows-blocked-gh-student--application-control-policy)
is blocking things.

Download these two:

- **Git** — [github.com/git-for-windows/git/releases/latest](https://github.com/git-for-windows/git/releases/latest)
  → the file starting with **`PortableGit`** and ending in `.7z.exe`
- **GitHub CLI** — [github.com/cli/cli/releases/latest](https://github.com/cli/cli/releases/latest)
  → **`gh_..._windows_amd64.zip`**

Then:

1. Run the PortableGit file. It doesn't install anything — it just unpacks.
   Point it at `C:\Users\YOURNAME\tools\PortableGit`.
2. Unzip the `gh` file into `C:\Users\YOURNAME\tools\gh`.
3. Open **Git Bash** — it's inside the PortableGit folder you just made.
4. Paste this, with your real Windows username in place of `YOURNAME`:

```
echo 'export PATH="$PATH:/c/Users/YOURNAME/tools/gh/bin"' >> ~/.bashrc
```

5. Close Git Bash, open a new one, and check both:

```
git --version
gh --version
```

Two version numbers means you're set — carry on from
[Step 3c](#3c-install-the-course-commands).

If the files unpack but refuse to *run*, that's application control blocking
them, not a download problem. Tell your instructor.

---

## Where did my lab folder go?

Labs download into `~/RAIK183H/Labs/` and homework into
`~/RAIK183H/Homework/`, unless you set a different folder with `gh lab --here`.
`gh lab clone` prints the full path it used, on the "downloaded to" line.

If you can't find it, check what the course folder is:

```
gh lab --check
```

and look at the **course folder** line. Open the folder with **File → Open
Folder** in VS Code. Nothing is broken and nothing is lost.

**You won't get a duplicate.** If you already downloaded an assignment
somewhere, `gh lab` finds that copy and uses it rather than making a second
one — so your work stays in one place.

**On Windows, is it inside OneDrive?** Downloads into a syncing OneDrive folder
sometimes fail partway. Keep your course folder somewhere plainly local, like
`C:\Users\YOURNAME\RAIK183H`.

---

## Nothing here helped

Run `gh lab --check`, copy **all** of the output, and bring it to your
instructor or a TA — in person, on Slack, whatever's faster. Include what you
typed and what it said back. Don't spend more than ten minutes stuck; that's
what we're here for.

> **TAs:** [TA-NOTES.md](TA-NOTES.md) covers the cases where the symptom is
> misleading or absent — the three failures that show up as silence, what
> `couldn't update — ask a TA` actually means, and which red lines repair
> themselves.

---

# Appendix: Practice on Your Own

Want to try Java outside of a lab? Make a folder anywhere, open it in your editor
(**File → Open Folder**), create a file named `HelloWorld.java`, and type this
in **by hand** — don't copy and paste, that's the whole point:

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, world!");
    }
}
```

Check that:

- You have the `.java` extension on your filename
- There are no extra spaces or typos
- All the brackets `{` and `}` match up

Then run it the same way as [Step 6a](#6a-run-your-program).

---

_If you have any trouble with these steps, raise your hand in class or ask your
instructor for help._
