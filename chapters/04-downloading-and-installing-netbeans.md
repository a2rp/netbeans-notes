# Chapter 04: Downloading and Installing NetBeans

## Download from the Apache release page

Use the official [Apache NetBeans downloads page](https://netbeans.apache.org/front/main/download/) to select a release. Open that release's page and read its supported runtime JDK list before downloading. At the time of writing, Apache NetBeans 32 is the current release and its page lists JDK 21, 25, and 27 for running the IDE. Releases and support ranges change, so always check the page for the version you choose.

The official release page provides a platform-independent binary ZIP and links to its SHA-512 checksum and PGP signature. Download the **binary** package for normal use. The **source** archive is for people building NetBeans itself; it is not the usual installer for a learner.

The release page may also list installers or packages supplied by community members. Apache explains that these convenience packages are not releases of the Apache Software Foundation and may bundle other components with separate license terms. If you use one, review its provider and package contents. The steps below use the official binary ZIP as a platform-independent option.

## Verify the download

After downloading the ZIP and the checksum file from the same official release page, calculate the local SHA-512 value in PowerShell:

```powershell
Get-FileHash .\netbeans-32-bin.zip -Algorithm SHA512
```

Compare the full `Hash` value with the official `.sha512` value. The filenames may differ when you download another release. If the values do not match, do not extract or run the archive; download it again and follow the official verification instructions. Advanced users can verify the `.asc` PGP signature using the release signing key instructions on Apache's page.

## Extract the binary ZIP on Windows

1. Confirm you already installed a JDK supported by the selected NetBeans release (Chapter 03).
2. Create a dedicated folder, for example `C:\Tools\Apache-NetBeans`.
3. Extract the ZIP into that folder using File Explorer or PowerShell.
4. Open the extracted `netbeans` directory and then its `bin` directory.
5. Start the Windows NetBeans launcher included in that package. Its exact filename can vary by release/package; use the executable present in `bin`, not a random similarly named file from another download.
6. If prompted for a Java runtime, select the JDK that is supported by that NetBeans release.

Example extraction from PowerShell, assuming the downloaded ZIP is in Downloads:

```powershell
$archive = Join-Path $env:USERPROFILE 'Downloads\netbeans-32-bin.zip'
$destination = 'C:\Tools\Apache-NetBeans'
New-Item -ItemType Directory -Force $destination | Out-Null
Expand-Archive -LiteralPath $archive -DestinationPath $destination
Get-ChildItem $destination
```

The archive often creates a versioned or `netbeans` subfolder. Inspect the result before building a shortcut. Do not extract over an older installation; use a separate directory so you can compare or remove versions cleanly.

On macOS and Linux, use the same official binary archive and extract it using the tools on that platform. Launch the platform's NetBeans executable/script from the extracted `bin` directory. Use the package manager only when the selected release page links to a package you intend to trust.

## First start

On first launch, NetBeans may create a user directory for caches, settings, plugins, and logs. This is separate from your project folder. Choose a location with write permission and enough disk space. Keep projects in a separate development folder; do not store source code inside the IDE installation directory.

If NetBeans asks which Java runtime to use, choose the supported JDK you verified in the previous chapter. The startup JDK launches the IDE. A project can later be configured with a different installed Java platform.

When the IDE opens, wait for background scanning and indexing to finish. The first launch can take longer while caches are created. Avoid force-closing it just because the welcome screen or project area takes a moment to appear.

## Confirm the installation

Use these checks:

1. The NetBeans start screen or **Help → About** identifies the product and version.
2. The IDE opens without a JDK startup error.
3. The Projects and Files windows can be opened from the **Window** menu.
4. The IDE can create or open a Java project after the project tools are available.

If you want to inspect the application launcher from PowerShell, list the extracted `bin` folder:

```powershell
Get-ChildItem 'C:\Tools\Apache-NetBeans\netbeans\bin'
```

Adjust the path to the actual extracted folder. The next chapters create a project and confirm that compile/run works.

## Troubleshooting

### NetBeans cannot find a Java runtime

Check the release page for its supported JDKs. Confirm that JDK is installed, then select it if the launcher allows configuration. Use `java -version` and `javac -version` to confirm the terminal JDK; the IDE may have a startup setting separate from the terminal's `PATH`.

### Windows says the archive is damaged or hash does not match

Download the ZIP and official checksum again from the same Apache release page. Confirm the checksum file corresponds to the exact ZIP and version. Do not disable security controls to force an unverified archive to run.

### The launcher immediately closes

Launch it from a terminal if the package supports it so error text remains visible. Check the JDK compatibility, file permissions, and the logs in the NetBeans user directory. Avoid installing into a protected folder if the archive extraction or user account lacks permission.

### Multiple NetBeans versions are installed

Each installation may have a separate application folder and user directory. Confirm which launcher shortcut points to which version. Keep the version required by a current project and remove older installations only after confirming they are no longer needed.

## Exercises and answers

1. **Which archive should a learner choose: the binary ZIP or source ZIP?**  
   **Answer:** The binary ZIP. The source archive is for building the IDE from source.

2. **Why compare a SHA-512 hash before extracting the ZIP?**  
   **Answer:** It checks that the downloaded file matches the value published for that release and was not corrupted or substituted in transit.

3. **Should you extract NetBeans over the previous version's folder?**  
   **Answer:** Prefer a separate versioned folder. It avoids mixing files and allows a clean comparison or removal.

4. **NetBeans runs with JDK 21. Does that mean every project must target Java 21?**  
   **Answer:** No. The IDE runtime and project JDK/target are separate configuration choices.

## Challenge: make a safe installation plan

Write a six-step plan to install a current NetBeans release on a Windows computer without relying on a bundled third-party installer.

### Example solution

1. Read the official Apache release page and note the supported IDE runtime JDKs.
2. Install and verify one compatible JDK.
3. Download the official binary ZIP and its checksum from that same release page.
4. Compare the local SHA-512 hash with the published value.
5. Extract into a new dedicated folder and run the package's Windows launcher from `bin`.
6. Confirm **Help → About** shows the expected release and later test a small project.

## Key takeaways

- Download the binary package from Apache's release page and check its supported JDK.
- Verify the archive's published checksum or signature before running it.
- Keep the IDE installation, its user directory, and your project folders separate.
- A community convenience installer is not automatically an Apache Software Foundation release.

## Official references

- [Apache NetBeans downloads](https://netbeans.apache.org/front/main/download/)
- [Apache NetBeans 32 release page](https://netbeans.apache.org/front/main/download/nb32/)
- [Apache NetBeans installation and integrity verification guidance](https://netbeans.apache.org/front/main/download/nb32/)
