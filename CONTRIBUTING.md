# Contributing a port to smaports

Welcome. AI-assisted ports are welcome here, as long as the AI help is disclosed
and a human takes responsibility for the work. The full rules are in
[`org-policy`](https://github.com/SmechMobile-Coalition/org-policy); this page
is the short version for submitting.

## How to submit

1. Fork this repository.
2. Create a branch from `submissions`.
3. Add your port (see "What to include").
4. Open a pull request **against the `submissions` branch** of this repository.

New work never goes straight to `main`, `maintained` or `archived`. It enters
through `submissions`. A port moves to `maintained` when someone commits to
maintaining it.

## Commit rules

Every commit needs two things:

```
Assisted-by: <tool and model>          # only if AI helped
Signed-off-by: Your Name <you@example.com>
```

- Use `git commit -s` to add the sign-off. It confirms you have the right to
  submit the work under its license
  ([Developer Certificate of Origin](https://developercertificate.org/)).
- The person who signs off is responsible for the change. An AI tool never
  signs off.
- Use `Co-authored-by:` only for human co-authors.
- If no AI was used, leave the `Assisted-by:` line out.

## What to include

- The device and SoC, and the kernel version the port targets.
- A short status: what works, what doesn't, and what is **untested**. Please do
  not claim something works unless you ran it on the device.
- Where the code came from (your own work, or an upstream project and commit),
  and the license of each part.
- Upstream credit: keep original authors on commits and keep license headers and
  files. If a patch needed changes to apply, say what changed.
- A layout that follows pmaports: for example
  `device/<category>/device-<vendor>-<codename>/` and
  `device/<category>/linux-<vendor>-<codename>/`.

## What not to include

- Secrets, keys, or personal data.
- Proprietary firmware or binary blobs that you do not have the right to
  redistribute. Say where users can get them instead.
- Code with no clear license. We can't accept it.

## Licensing

Your code keeps its license. Upstream code keeps its upstream license. The
license for **new original files** is still being decided by the organization
owner; it is the one open item in `org-policy`. Until it is decided, new files
carry the license of the project they modify (for example GPL-2.0 for Linux
kernel files).

## Sending things upstream

Do not send an AI-assisted patch to a project that does not accept AI-assisted
contributions. Read each project's current policy first. Do not send a patch to
an upstream project on someone else's behalf without their agreement.

## Questions

Open an issue in this repository or in `org-policy`.
