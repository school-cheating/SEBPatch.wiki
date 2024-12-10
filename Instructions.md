## Understanding the SEB Patch
This is a Patch to remove ALL the restrictions of Safe Exam Browser. It ships with Kiosk Mode completely off as well as almost no restrictions.
To apply this patch you need administrator privileges in the target machine. Note that this patch is done for demo purpouses only.
Chating in exams is forbidden and may lead to severe consequencies, you are responsible for what you do.
* The patch consists of modified and recompiled Safe Exam Browser files to remove restrictions
* When you hit patch on the patcher, it creates a backup copy of the original SEB files (if told to) and overwrites then the original files with patched ones
* This project is legal as it follows the MPL 2.0 license which is the license SEB is released with

## Getting started
* First, installing Safe Exam Browser is required. Go to the [SEB Official Website](https://safeexambrowser.org) and download it. The release must match the supported release mentioned in the repository README.md.
* Download the [latest release](https://github.com/usefulstuffs/SEBPatch/releases/latest) and open it up

## Patcher UI
![Patcher UI](https://github.com/user-attachments/assets/10128269-b081-4e80-a9f7-f65c9febccb7)

The UI is very simple and easy to understand:
* The text box writes the action the patch does and eventual errors
* The backup checkbox allows to backup original files before overwriting them with patched versions
* The Patch buttons starts the Patch process

## Patching
1. Close Safe Exam Browser
2. Run the patch
3. Uncheck Backup if you don't need it
4. Click patch
5. Review the logs if there's something wrong (in that textbox mentioned before)
6. Close the patch if you are satisfied and run Safe Exam Browser