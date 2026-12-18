---
title: "Extensions"
---

## Agents

Only administrators can manage agents. To create and configure Agents, go to `Settings` -> `Users & Devices` -> `Agents`; in that page you will be able to change the password of an agent, enabling or disabling, among other options.

![Screenshot: Agents](/images/docs/extensions/agent.png)

Use the `Create Agent` button to easily add a new agent. Please note that an agent can have more than one extension assigned, this does not mean that you should create more than one agent for a person.

![Screenshot: Create Agent](/images/docs/extensions/create_agent.png)

## Disable an agent

*Available from SwitchBoard 1.24.0.*

Agents can't be deleted, because their call records and voicemail stay filed under them. When someone leaves, disable their agent instead. Only administrators can disable or re-enable agents, and you can't disable your own account.

1. Go to `Settings` -> `Users & Devices` -> `Agents` and click **Disable** next to the agent.
2. The confirmation lists everything that still sends calls to them, such as inbound routes, phone menu options, queue failovers and Time Conditions, with a link to each. Those keep sending calls to the agent's phones, Follow Me and voicemail, which stay as they are.
3. Change where each of those sends calls, or click **Disable anyway** and change them later.

A disabled agent can't sign in by any method and is removed from their queues. Disabled agents are listed after the others, with **Rename** and **Re-enable** buttons. A disabled agent that still receives calls is flagged **Still receives calls from**, with the list of places.

To add someone new with a disabled agent's email address, re-enable that agent instead, or use another email address.

## View list of Extensions or Endpoints

Go to `Settings` -> `Users & Devices` -> `Extensions`, where you will find a list of all the existing extensions and their current connection status to the telephone system.

![Screenshot: Extensions](/images/docs/extensions/extension.png)

## Show the current caller after a transfer (Send PAI)

When a call is transferred, the agent who stays on the call starts talking to someone new. **Switchboard Cloud™** tells that agent's phone who the new person is, so the screen shows their name and number instead of the person who placed the call.

This is on by default for agent extensions. To see or change it, go to `Settings` -> `Users & Devices` -> `Extensions`, click `Edit` on the extension, and open the `Endpoint` tab. `Send PAI` sits next to `Send Rpid`.

![Screenshot: Send PAI on the Endpoint tab](/images/docs/extensions/extension_endpoint_send_pai.png)

* `Yes`: the phone is told when the other person changes. This is the recommended setting.
* `No`: the phone keeps showing the person the call started with. Use it only for a phone that has trouble with the update.
* `None specified`: the same as `No`.

Some phones also need a setting of their own before they show the new name. See [Set Up VoIP Phones](/docs/switchboard/phone_config/#show-who-you-are-talking-to-after-a-transfer).

## Create new Local Extension

To create a new extension to your agent, from which you are logged in, open your account menu at the bottom of the left menu and choose `My Settings`.

![Screenshot: Create New Extension](/images/docs/extensions/create_extension.png)

## Create new Mobile Extension

You can also use your mobile phone to make and receive calls from the **Switchboard Cloud™** interface. We recommend using a phone connected to the local network, but if you are out of the office one day you can use your cell phone and stay connected to the phone system.

To create a mobile extension go to `My Settings` -> `Create Extension`. Choose Mobile type, with any of the prefixes (but you cannot have more than one mobile extension with the same prefix). Note that the resulting extension number will be = the prefix + agent number.

![Screenshot: Remote Extension](/images/docs/extensions/mobile_extension.png)

The system will treat your cell phone as another extension, but internally there are some differences when connecting a call, since it will have an extra channel to connect with your device.

When a call to your mobile extension isn't answered within 30 seconds, or the phone is busy or off, the caller can leave you a voicemail, just as with a desk phone. The message shows the caller's own number. Calls from a queue, or invitations to a conference, don't go to voicemail this way.

You can also transfer calls from your mobile's keypad. See [Transfer Calls](/docs/switchboard/transfers/).

Remember that you can work with your cell phone if you make and answer calls from the **Switchboard Cloud™** Interface (not from your cell phone).

It's important that you tell the application which of your extensions you're currently connected from. To do this, easily configure your Primary extension in the dashboard at the top right, as you can see in the image below.

![Screenshot: Set Primary Extension](/images/docs/extensions/primary_extension.png)

## See which extension the web phone uses

*Available from SwitchBoard 1.25.0.*

Once the web phone is connected, its header shows the extension it is using next to the connection status, for example **Connected · Ext 8101**, in the full phone and in the popout. Hover it to see the extension with the name on the account. After you click **Disconnect**, the header shows **Disconnected**, without an extension.

## Change your password

*Available from SwitchBoard 1.25.0.*

1. Open your account menu at the bottom of the left menu and choose **My Settings**.
2. In **Security**, enter your **Current password**, then the **New password** twice (**New password** and **Confirm new password**).
3. Click **Submit**. You are signed out, and you sign in again with the new password.

The new password must be different from the current one and contain at least one lowercase letter, one uppercase letter, one digit and one special character, with 8 to 20 characters. This is the same rule as when you set your first password or recover a forgotten one.

After five wrong current passwords, SwitchBoard refuses every attempt for 15 minutes, even with the right password, and shows *Too many wrong attempts. Try again in 15 minutes*.

If you have forgotten your current password, ask an administrator to click **Reset Password** for you under `Settings` -> `Users & Devices` -> `Agents`.
