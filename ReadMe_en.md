# Secure P2P Encrypted Chat (P2P QQ Chat)

A simple peer-to-peer encrypted chat application using WebRTC (via PeerJS) and Web Crypto API. No server stores your messages - they go directly from one browser to another, fully End-to-End encrypted.

![P2P Encrypted Chat Interface](ui.png)

## 🔒 Features

- **Serverless Data**: Chat messages go directly from User A to User B using WebRTC peer-to-peer connections. No database stores your chats.
- **End-to-End Encryption**: Messages are encrypted using AES-GCM (256-bit) before they leave your browser and decrypted only when they reach the other person.
- **Client-Side Only**: Everything runs in your browser. Even if someone intercepted the P2P traffic, they would only see encrypted data.
- **No Installation**: Runs entirely in the browser - just open the HTML file.
- **Persistent ID Option**: Choose to remember your peer ID across sessions or generate a new one each time.
- **Interface**: English and Simplified Chinese, dark mode, resizable desktop window, mobile layout, and optional desktop notifications.
- **Chat**: Direct and group conversations, replies, timestamps, typing, emoji, read and delivery receipts, and optional message expiry.
- **Media**: Encrypted attachments up to 10 MiB, image previews, voice messages up to two minutes, and one-to-one WebRTC audio/video calls.

## 🚀 How to Use

1. **Download the file**: Download and save `p2p_qq_chat.html` file to your local device (PC, phone, etc)

2. **Open the file**: Open the `p2p_qq_chat.html` in two different browser tabs (or send the file to a friend)

3. **Pair**: Use the same updated file on both devices. Copy the first ID into the other device's Friend ID field, or display and scan the ID QR code. It contains no password. Agree on a password through a separate trusted channel; the dice button generates one.

4. **Choose ID persistence** (optional):
   - By default, the "Remember my ID" checkbox is checked, meaning your peer ID will be saved and reused across sessions
   - Uncheck it if you prefer a new random ID each time you reload the page
  
5. **Connect**: Enter the password before clicking Connect. The recipient checks the ID, enters the same password and accepts. Wait for “Password verified”. Do not accept unknown requests.
   
6. **Chat**: Enter sends, Shift+Enter inserts a line break. Attach or drop one file at a time. The settings menu controls expiry for new outgoing messages. Expiry removes local copies on cooperating clients, not screenshots or downloads. Read receipts mean the conversation was open in a visible tab.

7. **Group chat**: Use + to pair each participant directly with every other participant (up to eight links per browser). Select Group from the conversation picker. All members must have the same connected group; additional connections change membership. Check the IDs before sending. A mismatched recipient will discard group messages. Calls are direct only and require separate acceptance.

## 🔐 How It Works

### WebRTC (PeerJS)
- Uses PeerJS library to establish peer-to-peer connections
- The PeerJS cloud server is used only for initial signaling (finding each other)
- After connection, data flows directly between peers (P2P)
- Peer IDs can optionally be saved in browser localStorage for reuse across sessions

### Encryption (Web Crypto API)
- **Algorithm**: AES-GCM (Galois/Counter Mode) with 256-bit keys
- **Session establishment**: PBKDF2-SHA-256 (600,000 iterations, fresh 16-byte salt) and SPAKE2+ P-256 mutual confirmation (RFC 9383). Each connection keeps a non-exportable AES key in memory.
- **IV (Initialization Vector)**: Random 12-byte IV generated for each message
- **Shared Password**: Both users must enter the same password to derive matching encryption keys

### Security Notes
- 🔒 Messages are encrypted before transmission
- 🔒 Only users with the correct password can decrypt messages
- ⚠️ The password itself is never transmitted
- Password confirmation proves knowledge of the secret, not a person's identity. Peer IDs are not verified accounts. WebRTC calls use browser media encryption, not the chat AES key. Signaling infrastructure can observe connection metadata. Peers may learn one another's IP addresses.
- ⚠️ This is a demonstration project - for production use, consider additional security measures

## 🛠️ Technical Details

### Dependencies
- PeerJS 1.5.5, @cipherman/pake-js 0.1.1, qrcode-generator, jsQR and Lucide are embedded. No CDN scripts are needed. Internet access is still needed for default PeerJS signaling. Third-party notices are included in the HTML.

### Browser Compatibility
Requires a modern browser with support for:
- WebRTC
- Web Crypto API
- ES6+ JavaScript

The updated version was tested in Chromium with local signaling. Camera, microphone, clipboard and notifications depend on browser permissions and secure-context support. If local file permissions are restricted, serve the file over HTTPS or localhost.

### File Structure
```
.
├── p2p_qq_chat.html     # Standalone application
├── ReadMe.md            # Chinese documentation
└── ReadMe_en.md         # English documentation
```

## 📝 Code Overview

The application consists of several key components:

1. **PeerJS Initialization**: Creates a peer with a saved or random ID based on user preference
2. **ID Persistence**: Optional localStorage-based ID saving controlled by checkbox
3. **Connection Management**: Handles incoming and outgoing peer connections
4. **Encryption/Decryption**: Uses Web Crypto API for AES-GCM encryption
5. **UI Management**: Simple chat interface with message display

## 🆔 ID Persistence Feature

The application includes a **"Remember my ID"** checkbox (checked by default) that controls whether your peer ID is saved:

- **✅ Checked (Default)**: Your peer ID is saved in browser localStorage and reused when you reload the page. This means your contacts can use the same ID to reach you across sessions.
  
- **☐ Unchecked**: A new random ID is generated each time you reload the page. Use this for temporary or one-time conversations.

**How it works:**
- The preference is saved in `localStorage` and persists across sessions
- If enabled, your peer ID is automatically saved when generated
- A second tab gets a temporary ID if the remembered ID is in use, without overwriting the original
- You can toggle the setting at any time (reload required to apply changes)

## 🐛 Troubleshooting

**Connection fails:**
- Ensure both users have internet connection
- Check that the Friend's ID is copied correctly
- After an unexpected disconnect the initiator retries up to three times; the recipient must approve again. Use + and Connect to retry manually.
- If using a saved ID, try unchecking "Remember my ID" and reloading to get a fresh ID

**Decryption fails:**
- Both users must enter the **exact same** password
- Password is case-sensitive
- Check for extra spaces in the password

**Messages not sending:**
- Verify the selected conversation shows “Password verified”. Offline messages are not queued.

## 🎯 Use Cases

- Quick secure communication between two parties
- Educational demonstration of WebRTC and encryption
- Privacy-focused messaging without server storage
- Testing P2P connectivity concepts

## ⚠️ Limitations

- All participants must be online simultaneously
- History and drafts stay in memory across reconnects, not page reloads. Clear removes the local conversation only. Passwords are not saved to browser storage; the initiator retains the password in memory for retries.
- NAT/Firewall may block some P2P connections
- Demo-grade security (not audited for production use)

## 📜 License

This is a demonstration project. Feel free to use and modify as needed.

## 📅 History

| Date       | Author   | Description                                                |
|------------|----------|------------------------------------------------------------|
| 18/11/2025 | Gemini 3 | Created upon user request for a simple P2P encrypted chat demo |
| 19/11/2025 | TQ Ye    | Added checkbox to toggle saving/loading peer ID from localStorage (checked by default) |

## 🤝 Contributing

This is a simple demo project, but suggestions and improvements are welcome!

---

## ⚠️ Important Notice

**This software is provided as-is for educational demonstration purposes only.**

- No warranties of any kind are provided
- Do not use for sensitive or production data
- Authors accept no liability for misuse, data loss, or security issues

**Before production deployment, you must add:**
- Proper security audits
- Independently review the pre-1.0 SPAKE2+ implementation and protocol integration
- Verify peer identities and review media signaling and network privacy
- Other necessary security measures