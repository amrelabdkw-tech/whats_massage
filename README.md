# WA Scheduler for Android (open source, MIT)

Schedules WhatsApp messages. At the scheduled time it wakes the phone, opens the
chat with your text filled in, and an Accessibility Service taps Send.
No ads, no servers, nothing leaves your phone.

## Build the APK for free with GitHub (no installs)
1. Create a new GitHub repository (private is fine).
2. Upload everything in this folder, **including the hidden `.github` folder**.
   - Easiest: install Git, then in this folder run:
         git init
         git add .
         git commit -m "WA Scheduler"
         git branch -M main
         git remote add origin https://github.com/YOUR-NAME/YOUR-REPO.git
         git push -u origin main
   - Browser-only: drag the files into "Add file > Upload files", then create
     `.github/workflows/build.yml` with "Add file > Create new file" and paste the
     contents of the file with the same name from this project.
3. Open the repo's **Actions** tab. The "Build APK" run starts by itself (about 3-5 min).
4. Open the finished run, scroll to **Artifacts**, download **WAScheduler-APK**, unzip it.
5. Copy `app-debug.apk` to your phone and open it. Allow "install unknown apps" if asked.

(Or open the folder in Android Studio and press Run.)

## First-time setup on the phone (the app shows this checklist)
1. **Accessibility**: Settings > Accessibility > Installed/Downloaded apps > WA Scheduler > On.
   Android shows a warning; this is expected. On Android 13+ you may first need
   Settings > Apps > WA Scheduler > "..." menu > **Allow restricted settings**.
2. **Exact alarms**: allow.
3. **Display over other apps**: allow (needed to open WhatsApp from the background).
4. **Battery**: set to unrestricted. On Xiaomi/Huawei/Samsung also enable auto-start.

## WhatsApp and WhatsApp Business
Both are supported. Pick **Send with** for each message: *Auto* (WhatsApp if installed,
otherwise Business), *WhatsApp*, or *WhatsApp Business*. If both are installed and you want
Business, choose it explicitly. The service only presses Send inside the app it opened.
Cloned apps (Dual Apps, Second Space, Work profile copies) are not supported.

## Limits
- Recipients are phone numbers with country code (no group names, no attachments).
- A phone locked with PIN/pattern can't be unlocked by the app, so those sends fail.
  Swipe-only lock screens work.
- Unofficial automation: heavy or unsolicited sending can get a WhatsApp number restricted.
- WhatsApp updates can change the Send button; the code looks for its id and for the
  labels "Send" (several languages). Update `SendAccessibilityService.kt` if it breaks.
