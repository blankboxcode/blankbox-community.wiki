# Beta test checklist

We welcome one small result at a time. Use disposable sample records/files for changes, keep originals and recovery material intact, and stop if a result is unexpected. Do not replace your main library or perform a machine reboot just to finish this page while someone is using the server.

Record the exact Core version, device/OS, installation method, browser and filesystem when relevant. Mark each attempted check **pass**, **failed**, **partial** or **blocked**; unattempted checks remain untested. Report through [Beta test result](https://github.com/blankboxcode/blankbox-community/issues/new?template=04-beta-test.yml), with sample names and no private records. Measure timings only if you intend to report a number.

## Small everyday checks

| Check | Try | Expected result |
| --- | --- | --- |
| Installation/access | On a disposable Linux installation, choose one access mode and open the matching address. For option 2/3, try another trusted-network device. | Option 1 opens directly on the server; option 2 works by server IP; option 3 offers the same access plus `.local` where discovery works. The chosen port appears in the address. |
| Library selection | Select sample items, then change the numbered page, leave the section, or open a title. | Selection ends; a later bulk action cannot retain a stale selection. |
| EPUB pages | Open an authorized long EPUB, turn pages within a chapter, jump chapters, change text size and reopen. | Pages advance within the chapter, navigation remains usable and reading position is retained. Browser layout may vary. |
| Audiobook source | Open a sample book with an ebook and compatible audiobook file, listen and reopen each. | One book title retains separate file sources and distinct listening/reading positions. |
| Attach selected files | Review a few sample album tracks or episodes and attach them to one existing title. | The chosen title remains, source identities stay distinct, grouping is sensible and original files are unchanged. Ambiguous or complex records remain reviewable. |
| Missing provider covers | On a restored review copy, reconnect a provider, review the missing-cover count and confirm the action. | Available saved provider references fill missing covers; uploaded art, title IDs and other metadata choices remain. |

Existing basic Linux install, functional restore and practical real-library acceptance have been recorded. These checks add specific evidence; they do not reopen those passes or establish native Windows support.

## Separate recovery and platform checks

- Detailed recovery: compare stable item/source/copy IDs, edits, owner art, collections, managed-byte hashes and paired pack versions privately. Use the matching package and a new empty destination. Check source absence/reconnection using safe test copies; library recovery does not recreate original linked bytes.
- Full-machine reboot: plan it with the person using the server, retain recovery material and check service readiness/sign-in afterward. A Core restart alone is not this check.
- First-time onboarding: observe someone new follow the exact guide; record which steps required help and how long setup took if measured.
- Native Windows/NTFS: on a disposable Windows 10/11 x64 installation, check foreground/logon startup, update, rollback, restore and safe uninstall. Linux PowerShell simulation does not close these checks; Windows stays experimental.
- Intended devices and drives: report the actual browser, storage/network share, optical drive and format you tested. An isolated fixture or one device does not establish universal support.

Keep results scoped. A pass applies to the steps and environment you described; leave untested comparisons and hardware unclaimed.
