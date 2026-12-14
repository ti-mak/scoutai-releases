# ScoutAI

ScoutAI finds job openings on company career pages and job boards, and keeps track of which ones are new, saved, applied for or hidden. It runs on your own computer, and your saved jobs, settings and resume are stored there.

**[Download the latest version](https://github.com/ti-mak/scoutai-releases/releases/latest)** for Mac or Windows. The app's **Update** button checks this page for new versions.

![The list of open jobs in ScoutAI](docs/open-jobs.png)

![The job boards ScoutAI reads](docs/job-boards.png)

The companies and jobs in these screenshots are made up.

## What it does

- **Finds companies' own job boards** on 13 recruiting platforms, including Greenhouse, Lever, Ashby, Workable and Zoho Recruit, using Google searches.
- **Reads every open job** on each board it finds, so it catches matches Google never showed.
- **Adds six job feeds**, including We Work Remotely, Remote OK and the official WordPress job board.
- **Remembers what you've seen**: marks new jobs, notices many that have closed, and keeps your Saved, Applied and Hidden choices.
- **Searches on a schedule**, if you want it to, and can send new jobs to your email, a CSV file or a Google Sheet.
- **Compares jobs with your resume** and shows what's missing. This check runs on your computer.
- **Optional AI resume review** with Claude. It sends that job and your resume to Claude using your own Anthropic API key, only when you press the button.

## Which file to download

| Your computer | Download |
|---|---|
| Mac with Apple silicon (M1, M2, M3, M4…) | `ScoutAI-vX.Y.Z-mac-apple-silicon.zip` |
| Mac with an Intel processor | `ScoutAI-vX.Y.Z-mac-intel.zip` |
| Windows (64-bit) | `ScoutAI-vX.Y.Z-windows-x64.zip` |

The Windows version was built and checked on a Mac, and hasn't been fully tested on a real Windows PC yet. Windows may also warn you the first time you open it, because the app isn't signed. The Read Me First explains what to do.

Not sure which Mac you have? Apple menu › **About This Mac**: "Chip: Apple…" means Apple silicon, "Processor: Intel…" means Intel.

## Set up

1. Unzip the file and open **Read Me First**. It has the install steps, including the one-time "Open Anyway" step on a Mac (the app isn't notarized by Apple).
2. Open ScoutAI. The job feeds work straight away.
3. To search company job boards too, add a free [Serper.dev](https://serper.dev) key in **Settings**.

Nothing else needs installing.

## Already have ScoutAI?

Click the version number beside the ScoutAI name in the sidebar to check for updates and install them.

## Ignore the "Source code" links

GitHub adds "Source code (zip)" and "Source code (tar.gz)" to every release by itself. Here they only contain this page, not the app. The app's code is private. [Read how it was built](https://github.com/ti-mak/case-studies/blob/main/scoutai.md).
