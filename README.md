# Papa's Bike Works — Organization configuration

This special public repository must be named `.github` and owned by the `papasbikeworks` organization. GitHub displays `profile/README.md` on the organization profile and uses supported community health files as defaults for repositories that do not supply their own.

## Setup

1. Create a public repository named `.github` in the organization. Do not initialize it with a README.
2. Extract the supplied archive and open the `.github` directory in VS Code (enable hidden files if necessary).
3. Review the organization name and website links. Add the verified YouTube channel URL to `profile/README.md` and upload the official logo in organization settings.
4. Run the commands below from the extracted `.github` directory.

```bash
git init -b main
git add .
git commit -m "Initialize Papa's Bike Works organization profile"
git remote add origin https://github.com/papasbikeworks/.github.git
git push -u origin main
```

5. Visit https://github.com/papasbikeworks to verify the profile.
6. Enable private vulnerability reporting on applicable project repositories before accepting private reports through GitHub.

## Maintenance

Update the profile as projects are published. Each project should have its own license, README, print settings and testing notes.

The [organization licensing policy](LICENSING.md) describes the CC BY-NC-SA 4.0 default for models, design files, printable files and associated documentation. It covers attribution, sharing adaptations, commercial licensing and limits for functional objects. Each repository's license takes precedence. This configuration repository does not automatically apply a license to other repositories.

`AGENTS.md` applies to work in this repository; copy or adapt it into other repositories as needed. It is not automatically inherited by Codex across repositories.
