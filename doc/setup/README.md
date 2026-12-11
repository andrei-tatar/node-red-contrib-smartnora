# Setup guide

From a fresh Node-RED install to saying "Hey Google" in about ten minutes.

> This guide is also on the website: https://smart-nora.eu/guide

## Before you start

You will need:

- [Node-RED](https://nodered.org/docs/getting-started/) 4 or newer, running on Node.js 22 or newer.
- The **Google Home** app on your phone, signed in to the Google account you use with your speakers and displays.
- A Smart NORA account. It's free for up to 5 devices; you'll create it in step 2.

## 1. Install the nodes

In the Node-RED editor, open the main menu (top right) and choose **Manage palette**.

<img src="./palette-menu.png" width="300" alt="Node-RED main menu with Manage palette highlighted">

Switch to the **Install** tab, search for `smartnora` and click **install** next to **node-red-contrib-smartnora**.

<img src="./palette-install.png" width="560" alt="The Install tab of the palette manager showing node-red-contrib-smartnora">

Once installed, the Smart NORA nodes appear in the palette under the **nora** category — one node per device type: lights, switches, outlets, blinds, thermostats, sensors, locks and more.

<img src="./palette-nora-nodes.png" width="180" alt="The nora category in the Node-RED palette">

Prefer the command line? Run `npm install node-red-contrib-smartnora` in your Node-RED user directory (usually `~/.node-red`) and restart Node-RED.

## 2. Create an account

Go to the [sign-in page](https://smart-nora.eu/my-nora/login) and continue with Google or GitHub, or sign up with an email and password. If you sign up with email, open the verification link we send you before continuing.

You don't need to type these credentials into Node-RED — you'll link it to your account with one click in the next step.

## 3. Add devices to a flow

Drag a Smart NORA node into a flow — for example a **light** — and wire it to whatever actually drives your device. Commands from Google arrive on the node's output; send the device's real state to its input to keep Google Home in sync.

<img src="./flow.png" width="400" alt="A Node-RED flow with five Smart NORA light nodes, each showing its state under the node">

Double-click the node to edit it and click the **+** button next to **Config** to create a connection. In the configuration panel click **Login**: a Smart NORA window opens (sign in if asked) and asks you to confirm the link.

<img src="./link-account.png" width="400" alt="The Smart NORA window asking to link the Node-RED instance to the account">

Click **Link account**. The window closes and your email shows up in the configuration panel.

<img src="./config-node.png" width="400" alt="The nora config node editor with the email filled in after logging in">

The other settings are optional:

- **Home name** — the Google Home home your devices should go into, if you have more than one.
- **Group** — only needed when several Node-RED instances use the same account: give each one a different group. Left empty, the configuration node's id is used, so keep the same configuration node (or set a group) to avoid duplicate devices.
- **Two Factor** — ask Google to confirm, or to ask for a PIN, before running commands on these devices. Locks and garage doors require a PIN.
- **Local execution support** — lets Google speakers on your network send commands straight to Node-RED. See the [FAQ](../faq/README.md#how-does-local-execution-work).

Click **Update**, then **Done**, and **Deploy**. A green dot under the node means the device is synced. It now shows up in your [Smart NORA dashboard](https://smart-nora.eu/my-nora).

## 4. Link Google Home

Linking needs at least one deployed device, otherwise Google sends you back to the list of services.

1. Open the **Google Home** app and go to the **Devices** tab.
2. Tap **Add**, then **Works with Google Home**.
3. Search for **Smart NORA** and select it.
4. Sign in with the same account you used in step 2 and tap **Link account**.

Your devices appear in Google Home after a few seconds. From now on, devices you add, rename or remove in Node-RED are synced automatically.

## What next

- Try it: "Hey Google, turn on the office light".
- Control everything from the [dashboard](https://smart-nora.eu/my-nora), and install it as an app on your phone.
- Every node type is documented in detail in [doc/nodes](../nodes).
- Stuck? Check the [FAQ](../faq/README.md) or ask in the [community](https://github.com/andrei-tatar/node-red-contrib-smartnora/discussions).
