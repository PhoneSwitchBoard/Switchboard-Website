---
title: "Voicemail"
---

If you don't answer an incoming call, the caller can leave a voice message. You can access messages from your voicemail list in **Switchboard Cloud™** Dashboard.

Select the message you want to listen to by clicking on it, and it will be loaded into the player.

![Voicemail screenshot](/images/docs/voicemails/voicemail.png)

**Asterisk®** internally manages 3 folders to save the audio files of an agent's voice messages. These folders are `INBOX`, `Old` and `Deleted`.

A new message is stored in _INBOX_, an already listened to message goes to _Old_, and a deleted message goes to _Deleted_, so it's possible that your network administrator, accessing the server via SSH, can recover a file that you deleted by mistake.

## Set the time zone of a mailbox

*Available from SwitchBoard 1.23.0.*

When a caller listens to their messages by phone, SwitchBoard announces when each message was received. The mailbox's **Timezone** sets the time zone and the clock style of that announcement.

1. Go to **Voicemail > Mailboxes** and edit the mailbox.
2. Choose a **Timezone**. Each choice shows its time zone and clock style, for example **central24 (America/Chicago, 24-hour)**. The usual choices are central, central24, eastern, european and military.
3. Save the mailbox.

**Use System Default** uses your phone system's standard announcement.

A mailbox set up before 1.23.0 may show its old value followed by *not recognized*. That value doesn't change the announcement: pick one of the listed time zones and save. Saving the form without changing it keeps the old value.

## Choose what callers hear before the tone

*Available from SwitchBoard 1.24.0.*

When a caller reaches a mailbox, they can hear the mailbox's recorded greeting, the "Please leave your message after the tone" instructions, or both. Choose one of:

- **Greeting, then instructions** (the default)
- **Greeting only**
- **Instructions only**

**For every mailbox:** go to `Settings` -> `System` -> `General Settings` and pick the choice under **Voicemail greeting**, then click **Update**.

![The Voicemail greeting setting](/images/docs/voicemails/voicemail_greeting_settings.png)

**For one mailbox:** edit the mailbox and set **Voicemail greeting**. **Use system default** follows the setting above.

![The Voicemail greeting field on a mailbox](/images/docs/voicemails/mailbox_greeting.png)

**For a phone menu option** that sends callers to voicemail: the option has its own **Voicemail greeting** field with the same three choices. See [Phone Menus (IVR)](/docs/switchboard/ivr/).

The setting also applies when an agent sends a call to voicemail from the dashboard. To record a greeting, dial `*98` and the mailbox number. A temporary greeting, while one is recorded, plays first with every choice, in place of the greeting.

## Voicemail notifications

A mailbox can email each new message to the address in its **Email** field. Tick **Attach voicemail recordings to email notifications** to include the recording. To add the transcript of each message to these emails, see [Email each voicemail with its transcript](#email-each-voicemail-with-its-transcript).

SMS alerts for voicemail were removed in SwitchBoard 1.24.0, because carriers are shutting down the email-to-text gateways they depended on. Email notifications are unchanged.

## Transcribe every voicemail automatically

*Available from SwitchBoard 1.25.0.*

SwitchBoard can turn each new voicemail into text as soon as it arrives, with your default transcription engine. Only administrators can change this setting.

1. Go to **Settings > AI > AI Providers**.
2. In the **Automatic processing** panel, turn on **Transcribe every voicemail automatically**. It is off by default.

The switch needs an active AI provider that can transcribe. Without one, it can't be turned on and says why. It is separate from **Transcribe every call automatically**: each one can be on or off without the other.

With it off, a voicemail is only transcribed when someone opens its details and clicks **Transcribe**.

A voicemail's transcript can be seen by the people who can open that voicemail, and by administrators. Transcripts are produced automatically and may contain mistakes.

### Read a voicemail's transcript

Open a voicemail's details from your mailbox. Under **Voicemail Transcripts**, the most recent completed transcript is already selected and its text is shown. Choose another one from the list to read an older transcript.

![The Voicemail details window, with the newest completed transcript shown under Voicemail Transcripts](/images/docs/voicemails/voicemail_details_transcript.png)

## Email each voicemail with its transcript

*Available from SwitchBoard 1.25.0.*

SwitchBoard can send the voicemail emails itself, with the transcript of the message. Only administrators can change this setting.

1. Go to `Settings` -> `System` -> `General Settings`.
2. In **Voicemail settings**, under **Notification emails**, tick **Send voicemail emails from SwitchBoard, with the transcript**.
3. Click **Update**.

Each mailbox with an address in its **Email** field then gets one email per new voicemail, from SwitchBoard, in place of the standard voicemail email. The email shows who called, the mailbox, when the message was left and its length, and the transcript when there is one. When the mailbox has **Attach voicemail recordings to email notifications** ticked, the recording is attached.

When [automatic voicemail transcription](#transcribe-every-voicemail-automatically) is on, the email waits for the transcript, for up to about five minutes. It also works with transcription off: the email is then sent straight away, without a transcript. If a transcription fails, the email says that no transcript is available.

The **Open the voicemail** button in the email opens your mailbox with that voicemail's details, after you sign in. It only opens voicemails in mailboxes you can already see. If the voicemail was deleted after the email went out, SwitchBoard says *This voicemail is no longer available* and opens the mailbox.

Untick the box and click **Update** to go back to the standard voicemail email, without a transcript.

:::note
The setting can't be turned on while a mailbox with an email address is set to delete each message once it is emailed, because SwitchBoard would have nothing left to send. The page names those mailboxes. Ask support to turn that option off first.
:::
