# muse-gadget-pairing-issuer

A set of user-made commands and an operating procedure that turns an ESP32 with BLE into a "pairing issuer": it pairs first wearing the identity of a device without BLE (a Linux machine, for example), then reads out the connection information and hands it over.

No Bluetooth dongle, Bluetooth drivers, or Bluetooth configuration are required on the Linux machine.

The ESP32 pairing issuer handles the entire pairing process. The Linux machine only needs to receive the resulting connection credentials and store them in the appropriate location.

The ESP32 side only receives a dummy ID, returns the connection information, and returns its state. Creating the dummy ID and shaping the retrieved information into the form the receiving device needs are an agreed procedure on the Muse side. The procedure is part of the set; the code alone does not make it work.

![Issuer functions](issuer-functions-3in1.en.svg)

![Issuer pairing](issuer-pairing-explanation.en.svg)

## How it works

- The issuer (ESP32) boots un-setup every time and waits for pairing.
- If a dummy ID is inserted, it registers with that identity. If there is no dummy ID, it registers with the ESP32's own identity.
- Retrieving the connection information empties the dummy ID at the same time. Rebooting returns it to its plain state.
- The issuer ESP32 itself never becomes the everyday device for an issued identity.

The key parts are the two ends. At the entrance, a dummy ID is created following the Linux SDK's identity generation, checked so it does not collide with your own device registrations. At the exit, the retrieved connection information is shaped into a form the receiving device can use as-is, and saved. The pairing in the middle is the stock mechanism.

To make this reliable, the Linux SDK is installed inside Muse's VM. The dummy ID is created by the SDK's identity generation, and the assembled connection-information set is read back by the SDK in the VM to check its form before handing it over. Instead of imitating the procedure from a written description, it is checked with the same code as the real thing.

## Commands (user-made)

These are not stock SDK commands; they are user-made commands.

### `issuer.set_dummy`

The ESP32 receives a dummy ID. An empty string, or omitting it, erases the dummy ID.

- The dummy ID format is a 17-character MAC-shaped string `AA:BB:CC:DD:EE:FF` (six hex byte pairs, colon-separated). Upper or lower case is accepted; it is stored in uppercase.
- The low two bits of the first byte are `10` (unicast, locally administered). The first byte ends in `x2`, `x6`, `xA`, or `xE`.
- The last three bytes are the suffix, six uppercase hex digits. The identity becomes `gadget-<six lowercase digits>`.
- Check `dummy_present: true`, the suffix, and `restart_required: true` in the reply. The identity has not changed yet at this point; the dummy ID takes effect after a reboot.
- No registration deletion or unpairing is needed.

### `issuer.get_credentials`

With no arguments, returns the connection information as JSON and empties the dummy ID at the same time.

- The reply contains `access_token`, `refresh_token`, and `node_id`, plus `username`, `api_url`, `api_url_v2`, `noise_host`, `vm_url`, and `sdk_token_hint` when stored. Optional fields that are not stored do not appear at all.
- The reply carries `dummy_present: false`, the mark that the dummy ID was emptied when the information was retrieved.
- Errors are `not_paired` when there is no pairing information (the dummy ID is kept) and `store_failed` when emptying the dummy ID fails (no connection information is returned).
- Even after it has been emptied, the information can be retrieved again before a reboot. Rebooting clears it through the un-setup step, so that is the retrieval deadline.
- The reply is material equivalent to the Linux side's `pairing.json`. To make a set to carry to another device, an `identity.json` made from the dummy MAC and the `sdk_token` body are additionally needed.

### `issuer.get_state`

A read-only survey command. It returns all the information thought necessary for connecting, but secrets only as length and hash. It does not empty the dummy ID. Keep it distinct from `issuer.get_credentials`.

## The agreed procedure

### 1. Create a dummy ID (Muse side)

Follow the Linux SDK's pairing identity code. The reference is `identity.generate_mac()` in the Linux SDK inside the VM.

- Make six random bytes with `os.urandom(6)` and set the first byte to `(b & 0xFC) | 0x02`, making it unicast and locally administered.
- The form is a lowercase colon-separated MAC; the last six digits are the suffix, and the identity is `gadget-<suffix>`.
- After creating it, check that it does not collide with the suffixes in your own device registration list; if it does, create another. Collisions are decided by the suffix, not the whole MAC.

### 2. Set the dummy ID

While the issuer is connected, pass the dummy ID's MAC to `issuer.set_dummy`. Check `dummy_present: true`, the suffix, and `restart_required: true` in the reply.

### 3. Reboot and pair

Rebooting the issuer brings it up un-setup, waiting to pair with the dummy ID's identity. Register with that identity.

### 4. Retrieve the connection information

After pairing and connecting, retrieve it with `issuer.get_credentials` before rebooting. Check that the `node_id` suffix matches the dummy ID and that `dummy_present: false`.

### 5. Convert to the Linux form and save (Muse side)

Instead of handing over what was retrieved as-is, convert it into the form the Linux SDK connects with, and save it as a connection-information set.

- `identity.json`: the dummy MAC in lowercase.
- `pairing.json`: the retrieved fields plus `token_type: "device"` and `access_token_saved_at` set to the assembly time, with `vm_url` dropped. Check that `sdk_token_hint` matches the `sdk_token` being placed.
- `sdk_token`: the body, placed as a separate file.

The assembled set is read back by the Linux SDK in the VM to check its form.

### 6. Hand it to the Linux machine

Place the saved set in the Linux machine's state dir and start the daemon. No BLE pairing is done on that machine.

The issuing flow is one set: create a dummy ID, set it, reboot and pair, retrieve (emptying at the same time), convert to the Linux form and save, hand it to the Linux machine.

## Patch

- `issuer_complete_get_credentials_clear.patch`: a single patch against Muse Gadget SDK `093f530`. It touches seven files.
- The board's sdkconfig overlay is not included in the patch. Setting the `CONFIG_HOMEHUB_PAIRING_ISSUER_COMMAND=y` flag and placing the `sdk_token` are build-side steps. The command addition is opt-in and disabled by default.

## Verified scope

- Tested hardware: ESP32-S3 DevKitC-1 (used as the issuer). The receiving side for issued identities was a NanoPi NEO3 and an R2S (Linux machines).
- One full cycle has been verified on real hardware: insert a dummy ID, reboot, pair with that identity, and read out the connection information with `issuer.get_credentials`. Transplanting an issued identity into a NanoPi NEO3 and an R2S and connecting has also been verified.
- With a dummy ID inserted, retrieving before a reboot empties the dummy ID at retrieval time, and after rebooting it can pair in its plain state; this has been verified on real hardware.

## Notes

- The retrieved connection information is material that can connect with that identity. Keep its storage and hand-over within a range you can manage yourself.
- Deleting an issued registration is not part of the issuing procedure. Switching is done by the ESP32-side un-setup at boot.
