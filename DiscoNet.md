## `Config`

Disco configuration
```csharp
public class DiscoNet.Config

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Boolean` | HalfDuplex | By default a noise protocol is full-duplex, meaning that both the client  and the server can write on the channel at the same time. Setting this value  to true will require the peers to write and read in turns. If this requirement  is not respected by the application, the consequences could be catastrophic | 
| `KeyPair` | KeyPair | The current peer's keyPair | 
| `Byte[]` | PreSharedKey | A pre-shared key for handshake patterns including a `psk` token | 
| `Byte[]` | Prologue | Any messages that the client and the server previously exchanged in clear | 
| `Byte[]` | RemoteKey | The other peer's public key | 
| `Byte[]` | StaticPublicKeyProof | If the chosen handshake pattern requires the current peer to send a static  public key as part of the handshake, this proof over the key is mandatory  in order for the other peer to verify the current peer's key | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `NoiseHandshakeType` | HandshakePattern | the type of Noise protocol that the client and the server will go through | 
| `PublicKeyVerifierDeligate` | PublicKeyVerifier | Public key verifier Delegate method | 


Static Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | DiscoDraftVersion | Implemented draft version | 
| `String` | NoiseDH | Implemented DH funtion | 
| `Int32` | NoiseMaxPlaintextSize | Noise max plaintext size | 
| `Int32` | NoiseMessageLength | Max max message len | 


## `KeyPair`

Asymmectic x25519 keypair
```csharp
public class DiscoNet.KeyPair
    : IDisposable

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Byte[]` | PrivateKey | Private key | 
| `Byte[]` | PublicKey | Public key | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Dispose() | Dispose object and free resourses | 
| `String` | ExportPublicKey() | Export public key as hex string | 
| `void` | ImportPublicKey(`String` hex) | Import public key from hex string | 


