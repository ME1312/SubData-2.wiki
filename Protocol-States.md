This page explains the various states a SubData Data Connection will go through during it's life. This may be useful to those who need to emulate such a connection in a different programming language.

## PRE_INITIALIZATION
This is the automatic default state that a connection is in after it is accepted. The goal of this state is to make sure that both ends are actually SubData and not some other protocol. To accomplish this, we will only accept a packet with ID `0x0000` and receiver class `InitPacketDeclaration`.
<br><br>

**Special properties active during this state:**<br>
* Only `InitPacketDeclaration` (`0x0000`) may be sent and received
* `InitialProtocol` overrides app-defined packet registration
* If an unhandled exception occurs, we immediately disconnect with `PROTOCOL_MISMATCH`
<br>

**Overview of packets sent during this state:**
```
[Server -> Client]: InitPacketDeclaration(Integer version)
[Server <- Client]: InitPacketDeclaration(Integer version)
```
<br>

### InitPacketDeclaration
This packet signals that the connection is a SubData connection. The version of this packet also serves as the version of the protocol as a whole.
<br><br>

## INITIALIZATION
This state becomes active after having received `InitPacketDeclaration`. The goal of this state is for SubData to setup the connection. This is done through a string of multiple packets.
<br><br>

**Special properties active during this state:**<br>
* `InitialProtocol` overrides app-defined packet registration
* If an unhandled exception occurs, we immediately disconnect with `PROTOCOL_MISMATCH`
<br>

**Overview of packets sent during this state:**
```
[May be repeated as needed]: {
    [Server -> Client]: InitPacketChangeEncryption(String cipher, @Nullable String key)
    [Server <- Client]: InitPacketChangeEncryption()
}
[Server -> Client]: InitPacketPostDeclaration(UUID client_id, String protocol_name, Version protocol_version)
[Server <- Client]: InitPacketPostDeclaration()
[Server -> Client]: InitPacketLogin(Boolean required)
[Server <- Client]: InitPacketLogin(@Nullable Map login_data)
[Server -> Client]: InitPacketChangeState()
[Server <- Client]: InitPacketChangeState()
```
<br>

### InitPacketChangeEncryption
The goal of this packet is to keep the bad guys out and/or encrypt any data beyond this point. Immediately after this packet is sent the reader is instructed to switch ciphers, so whether you like it or not, you better start sending encrypted data after receiving this packet.
<br><br>
Because of its position, being the packet immediately sent after receiving `InitPacketDeclaration`, it's impossible to avoid. Attackers at this point would only be able to send one rogue packet before the reader switches, but since only the `InitialProtocol` is active, there isn't really anything they can do with just one packet. These factors make your SubData connection secure.
<br><br>
This packet may be sent multiple times if the current cipher implements `CipherFactory` and the cipher string denotes switching between multiple ciphers (`RSA/AES`, for example). The `key` field will always be populated after the first switch.
<br><br>

### InitPacketPostDeclaration
The goal of this packet is to verify that the app-defined protocol matches the one on the other end. Additionally, the client is made aware of it's server-assigned UUID with this packet.
<br><br>

### InitPacketLogin
The goal of this packet is to perform authentication on a user and determine if they're allowed to use this network. Use cases for this packet would be if, for example, you are using a keyless cipher (like Diffie-Hellman or Null Encryption) and would still like to set a password or if you want to create a system where only certain users have access to certain things.
<br><br>
As for how we keep people from bypassing this packet, well, we don't really. However, they won't be able to escape the `INITIALIZATION` state until they login unless logging in is not `required`.
<br><br>

### InitPacketChangeState
This packet signals that initialization tasks have finished, so we should switch the app-defined protocol. The packet will only perform this action, however, if the user has logged in or logging in was not required.
<br><br>

## POST_INITIALIZATION
This state becomes active after having received `InitPacketChangeState`. The goal of this state is for apps to preform setup actions on the connection using their own protocol.
<br><br>

**Special properties active during this state:**<br>
* Only packets that implement `InitialPacket` may be sent
<br>

**Overview of known packets sent during this state:**
```
[May be repeated as needed]: {
    [Server -> Client]: InitPacketVerifyState(Boolean continue_postinit)
    [Server <- Client]: InitPacketVerifyState(Boolean is_ready, Boolean continue_postinit)
}
```
<br>

### InitPacketVerifyState
The goal of this packet is to verify that the state on the other end has changed. If the state has not changed yet, we'll send this packet again until it does. This check is important because the previous state was using a completely different set of registered packets.
<br><br>
Additionally, this packet is used to decide whether or not to switch to the `READY` state immediately or to stay and run the `POST_INITIALIZATION` queue. Typically, if there are no packets queued for `POST_INITIALIZATION` on both ends (so both ends return `false` on `continue_postinit`), we switch to the `READY` state.
<br><br>

## READY
This state becomes active either after having received `InitPacketVerifyState` or when the app-defined initialization protocol makes it so. This state defines a SubData Connection that's ready for actual data.
<br><br>

**There are no special properties active in this state.**
<br><br>
**We cannot predict what sorts of packets would be sent during this state.**
<br><br>

## CLOSING
This state becomes active either after having recieved `PacketDisconnect` or when the app requests the connection to close. The goal of this state is to let the other end know that we're disconnecting so that the connection can close gracefully (without throwing errors). However, we will only actually wait 5 seconds for this transaction to occur. If we cannot disconnect gracefully within 5 seconds, we will disconnect forcibly.
<br><br>

**Special properties active during this state:**<br>
* Only `PacketDisconnect` or `PacketDisconnectUnderstood` may be sent
* Only `PacketDisconnectUnderstood` (`0xFFFE`) may be received (ignoring all others)
<br>

**Overview of packets sent during this state:**
```
[Disconnecting -> From]: PacketDisconnect()
[Disconnecting <- From]: PacketDisconnectUnderstood()
```
<br>

### PacketDisconnect
This is the notification packet. Upon receiving this, the connection's state should change to `CLOSING` to match the other end and send `PacketDisconnectUnderstood`.
<br><br>

### PacketDisconnectUnderstood
This packet signals that it is now safe to disconnect. Upon receiving this, the connection should be closed if we're in the `CLOSING` state.
<br><br>

## CLOSED
The connection automatically skips to this state when it is closed. This state defines a SubData Connection that is closed.
<br><br>

**Special properties active during this state:**<br>
* No packets can be sent or received
<br>

**No packets can be sent during this state.**
<br>

<br>