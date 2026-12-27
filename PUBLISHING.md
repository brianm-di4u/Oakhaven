# Publishing a new version

For maintainers. The files people download are **assets of a GitHub Release** in this repository. They are never committed
to git, and `.gitignore` keeps them out.

## Before anything is uploaded

1. **Work on a copy.** Keep the original build unchanged.
2. **Look for private information** in the texts, the pictures (metadata too) and everything the setup file unpacks:
   names, e-mail addresses, Windows user names, folder paths, keys. Unpack the setup file without starting it, and
   extract the packed game data as well. Unreal can write source folder paths into the program and into imported fonts
   and pictures.
3. **Check the licenses** of everything that is packed, and update `THIRD-PARTY-NOTICES.md`.
4. **Name the file without spaces**, with the kind and the date or version, for example
   `Oakhaven-Demo-Setup-2026-12-24.exe`.

## A new demo

Use the tag `demo-YYYY-MM-DD`, and `demo-YYYY-MM-DD-2` for a second version on the same day. Put the setup file,
`HOW-TO-INSTALL.txt`, `LICENSE`, `THIRD-PARTY-NOTICES.md` and `SHA256SUMS.txt` in a folder called `release` (ignored by git). Write the notes in `release/notes.md`: what is new, what the
PC needs, how to install, what Windows may show, and the checksum.

**The license note goes with every release:** add `LICENSE` and `THIRD-PARTY-NOTICES.md` to its files, and repeat the note
in the release notes.

```bash
cd release
sha256sum Oakhaven-Demo-Setup-YYYY-MM-DD.exe HOW-TO-INSTALL.txt LICENSE THIRD-PARTY-NOTICES.md > SHA256SUMS.txt
gh release create demo-YYYY-MM-DD --repo brianm-di4u/Oakhaven --draft \
  --title "Oakhaven demo, Month D, YYYY" --notes-file notes.md \
  Oakhaven-Demo-Setup-YYYY-MM-DD.exe HOW-TO-INSTALL.txt LICENSE THIRD-PARTY-NOTICES.md SHA256SUMS.txt
```

A draft is only visible to maintainers. Download the files from it again and compare size and checksum with the originals:

```bash
gh release download demo-YYYY-MM-DD --repo brianm-di4u/Oakhaven --dir check
cd check && sha256sum -c SHA256SUMS.txt
```

If everything matches, publish it:

```bash
gh release edit demo-YYYY-MM-DD --repo brianm-di4u/Oakhaven --draft=false --latest
```

GitHub cannot mark a pre-release as the latest release, so demos are normal releases. Their title and notes say that they are
test versions.

Then change the entry in the website's content file for Oakhaven (version, date, tag, file name, size, checksum). Its
README shows an example. Never replace a file in a published release: make a new release, so that old checksums stay true.

## The full game

Use a version tag such as `v1.0.0`.

**Size limit: every file in a release must be smaller than 2 GiB** (2,147,483,648 bytes). A release may have up to 1,000
files, and GitHub states no limit for their total size. The demo is about 0.9 GB. When the full game is larger:

1. **Make it smaller first.** Build the Shipping version, which leaves out debugging and measuring tools. Keep Unreal's
   compression for the packed data on, and leave out unused textures and languages.
2. **Then split it.** Publish a small setup file together with numbered data files of at most 1.9 GB each, for example
   `Oakhaven-Setup-1.0.0.exe`, `Oakhaven-Setup-1.0.0-1.bin` and `Oakhaven-Setup-1.0.0-2.bin`. People put all of them in
   one folder and open the setup file. The setup file must check that every part is there and that its checksum is right
   before it installs. The demo's setup file carries all its data inside and cannot read separate parts yet, so this
   needs a change to the setup program first.

The website already accepts several files for one release and lists each with its size and checksum.

## Signing

The demo's setup file is not signed, so Windows may warn before it starts. If a later version is signed, sign it before
the checksum is made, and change the text about the warning here, in `README.md` and on the website.
