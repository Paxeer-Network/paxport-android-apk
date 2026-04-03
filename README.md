<!--
parent:
  order: false
-->
<p align="center">
  <img src="https://raw.githubusercontent.com/Paxeer-Network/ecosystem-brandkits/refs/heads/main/paxport/paxport-icon-t-b.png" alt="Paxeer Network" width="400">
</p>


<p align="center"> 
  
 # Paxeer Wallet — Android Beta

Self-custody wallet for Paxeer Network. Send, receive, swap, and browse DApps — all from a native Android experience.

---

## Download

Grab the latest APK from the [Releases](../../releases) tab and sideload it on your Android device.

**Minimum requirements:** Android 7.0 (API 24) or higher.

---

## What's Inside

Paxeer Wallet wraps the production web app in a native Android shell via Capacitor, adding capabilities that a browser PWA can't deliver:

- **Native DApp Browser** — a real Android WebView with `window.ethereum` (EIP-1193) injection. Connect to any DApp the same way you would with MetaMask or Phantom.
- **Biometric Unlock** — fingerprint and face authentication via the device's native biometric API. Your PIN is encrypted at rest; biometrics gate decryption.
- **Deep Links** — open `web+paxeer://` links directly in the wallet.
- **Android Back Button** — hardware back navigates within the DApp browser, or minimizes the app from the home screen.
- **Dark UI** — status bar and splash screen match the Paxeer brand (#050505).

The wallet connects to `https://paxportwallet.com`. Updates to the web app are reflected instantly — no APK rebuild required for most changes.

---

## Install (Sideload)

1. Download `app-debug.apk` (or the signed release APK) from Releases.
2. On your Android device, go to **Settings → Apps → Special access → Install unknown apps** and allow your browser or file manager.
3. Open the downloaded APK and tap **Install**.
4. Launch **Paxeer Wallet** from your app drawer.

> If you see a Play Protect warning, tap **Install anyway**. This is expected for APKs distributed outside the Play Store.

---

## Supported Features

| Feature | Status |
|---|---|
| Portfolio & token balances | Available |
| Send & receive PAX and tokens | Available |
| Token swap | Available |
| DApp browser with wallet injection | Available |
| Biometric unlock (fingerprint / face) | Available |
| QR code scanning | Available |
| Push notifications (FCM) | Coming soon |
| Transaction signing in DApp browser | Available |
| EIP-6963 provider announcement | Available |

---

## DApp Browser

The in-app browser injects an EIP-1193 compatible `window.ethereum` provider into every page. DApps see Paxeer Wallet as a standard Ethereum provider and can:

- Request account access (`eth_requestAccounts`)
- Read chain ID and accounts
- Sign messages (`personal_sign`, `eth_signTypedData_v4`)
- Send transactions (`eth_sendTransaction`)
- Receive events (`accountsChanged`, `chainChanged`)

Supported DApps include Sidiora DEX, HyperPaxeer, Sidiora.Fun, CrossVerse, PaxScan, and any EVM-compatible web3 application.

---

## Network

| Parameter | Value |
|---|---|
| **Network** | Paxeer Network |
| **Chain ID** | 125 (`0x7d`) |
| **RPC** | `https://public-rpc.paxeer.app/rpc` |
| **Explorer** | [paxscan.io](https://paxscan.io) |
| **Native token** | PAX |

---

## Security

- Private keys never leave the device. All key material is stored in the browser's local storage within the app's sandboxed WebView.
- Biometric enrollment encrypts your PIN with AES-256-GCM. The encryption key is gated behind the device's native biometric check.
- The app connects exclusively over HTTPS. Mixed content is blocked.
- No analytics or tracking SDKs are included.

---

## Known Limitations (Beta)

- **Push notifications** are not yet active. Requires Firebase Cloud Messaging setup.
- **Debug build** — the APK is signed with a debug key. A production-signed release will follow.
- **No auto-update** — you'll need to manually download and install new APK versions.

---

## Feedback

Found a bug or have a suggestion? Open an issue in this repository or reach out to the Paxeer team directly.

---

**Package:** `com.paxeer.wallet`
**Version:** 1.0 (beta)
**Build:** debug
</p>
