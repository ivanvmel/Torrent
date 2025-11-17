# Torrent - A BitTorrent Client Implementation in Ruby

Mike and Ivan's BitTorrent Client, implemented in Ruby as an educational exploration of the BitTorrent protocol.

## Overview

This repository contains a Ruby implementation of a BitTorrent client that demonstrates the core concepts and mechanics of the BitTorrent peer-to-peer file sharing protocol. The implementation focuses on the fundamental aspects of the protocol, including metainfo file parsing, tracker communication, peer discovery, and the peer wire protocol.

## BitTorrent Protocol Background

The BitTorrent protocol is a peer-to-peer file sharing protocol that distributes the load of file distribution across multiple peers. Unlike traditional client-server downloads, BitTorrent breaks files into small pieces and allows peers to download different pieces from different sources simultaneously, while also uploading pieces they have to others.

### Key Protocol Concepts

1. **Metainfo Files (.torrent)**: Contains metadata about the files to be shared and information about the tracker
2. **Tracker**: A server that coordinates peers by maintaining a list of clients participating in the distribution
3. **Peers**: Other clients participating in the file sharing swarm
4. **Pieces**: Files are divided into fixed-size pieces that can be downloaded and verified independently
5. **Info Hash**: A SHA-1 hash of the metainfo that uniquely identifies the torrent
6. **Peer Wire Protocol**: The TCP-based protocol peers use to communicate and exchange pieces

## Repository Structure

```
MI_Torrent/          # Main implementation directory
├── Main.rb          # Entry point - orchestrates the torrent download process
├── Metainfo.rb      # Parses .torrent files and manages tracker communication
├── Peer.rb          # Implements the peer wire protocol and peer communication
├── Bitfield.rb      # Tracks which pieces each peer has
├── Message.rb       # Data structure for peer wire protocol messages
├── MI_File.rb       # Represents files in multi-file torrents
├── bencode.rb       # BEncode encoding/decoding support
└── bencode/         # BEncode implementation details
    ├── decode.rb
    ├── parser.rb
    └── core_ext/

bin/                 # Binary/executable directory (currently empty)
ruby_torrent/        # Additional Ruby torrent implementation (currently empty)
```

## Implementation Details

### 1. BEncode Encoding/Decoding (`bencode.rb`, `bencode/`)

**BitTorrent Protocol Context**: The BitTorrent protocol uses BEncode (Bencode) as its serialization format for metainfo files and tracker responses. BEncode supports four data types:
- Integers: `i<number>e` (e.g., `i42e`)
- Strings: `<length>:<string>` (e.g., `4:spam`)
- Lists: `l<elements>e` (e.g., `li42ee`)
- Dictionaries: `d<key-value pairs>e` (e.g., `d3:bar4:spam3:fooi42ee`)

**Implementation**: The `bencode.rb` module provides encoding and decoding functionality to parse `.torrent` files and interpret tracker responses.

### 2. Metainfo File Parsing (`Metainfo.rb`)

**BitTorrent Protocol Context**: A `.torrent` file (metainfo file) contains:
- `announce`: URL of the tracker
- `announce-list`: List of backup trackers (optional)
- `info`: Dictionary containing file(s) information
  - `name`: Suggested filename or directory name
  - `piece length`: Size of each piece in bytes
  - `pieces`: Concatenated SHA-1 hashes of all pieces
  - `length`: File size (single-file mode)
  - `files`: List of files (multi-file mode)

**Implementation** (MI_Torrent/Metainfo.rb):
- **Lines 41-43**: Extracts piece length and calculates number of pieces
- **Lines 53-66**: Handles both single-file and multi-file torrents
- **Lines 68-77**: Parses piece hashes (20 bytes each) for integrity verification
- **Lines 87-93**: Extracts tracker URLs, filtering out UDP trackers (not implemented)
- **Line 100**: Computes the info_hash - a SHA-1 hash of the bencoded info dictionary, used to identify the torrent uniquely
- **Line 109**: Initializes a bitfield to track which pieces have been downloaded

### 3. Tracker Communication (`Metainfo.rb:115-198`)

**BitTorrent Protocol Context**: Trackers are HTTP(S) servers that help peers discover each other. Clients make GET requests to the tracker with parameters:
- `info_hash`: Identifies the torrent (20-byte SHA-1 hash, URL-encoded)
- `peer_id`: Unique identifier for the client (20 bytes)
- `port`: The port the client is listening on
- `uploaded`, `downloaded`, `left`: Statistics about the download
- `compact`: Request compact peer list format
- `event`: Can be "started", "completed", or "stopped"

The tracker responds with a bencoded dictionary containing:
- `interval`: How often to re-announce
- `peers`: List of peers (in compact format: 6 bytes per peer - 4 for IP, 2 for port)

**Implementation**:
- **Lines 124-136**: Constructs tracker request parameters per the protocol specification
- **Lines 141-148**: Sends HTTP GET request to tracker
- **Lines 153-156**: Parses bencoded tracker response
- **Lines 160-179**: Decodes compact peer list format (6 bytes per peer) into Peer objects
  - Bytes 0-3: IP address (one byte per octet)
  - Bytes 4-5: Port number (big-endian 16-bit integer)

### 4. Peer Wire Protocol (`Peer.rb`)

**BitTorrent Protocol Context**: Once peers are discovered, they communicate using the Peer Wire Protocol over TCP. The protocol consists of:

1. **Handshake** (68 bytes):
   - 1 byte: Protocol string length (19)
   - 19 bytes: Protocol string ("BitTorrent protocol")
   - 8 bytes: Reserved bytes (for extensions)
   - 20 bytes: Info hash
   - 20 bytes: Peer ID

2. **Messages**: After handshaking, peers exchange messages with format:
   - 4 bytes: Message length
   - 1 byte: Message ID
   - Variable: Payload (if any)

**Message Types**:
- `0`: Choke - "I'm not sending you data"
- `1`: Unchoke - "I'll send you data now"
- `2`: Interested - "I want data from you"
- `3`: Not Interested - "I don't want data from you"
- `4`: Have - "I have piece X"
- `5`: Bitfield - "Here's what pieces I have" (sent after handshake)
- `6`: Request - "Send me this block of data"
- `7`: Piece - "Here's the block you requested"
- `8`: Cancel - "Cancel my request"

**Implementation**:
- **Lines 10-24**: Defines message type constants per protocol specification
- **Lines 27-35**: Constructs handshake string according to protocol format
- **Lines 36**: Initializes peer's bitfield to track which pieces this peer has
- **Lines 40-43**: Implements choking/interested state machine (core BitTorrent mechanism for managing bandwidth)
- **Lines 65-91**: `handshake()` method
  - **Line 70**: Opens TCP connection to peer
  - **Line 71**: Sends 68-byte handshake
  - **Line 73**: Receives peer's handshake response
  - **Lines 75-82**: Verifies info_hash matches (ensures peer is sharing the correct torrent)
- **Lines 97-178**: `recv_msg()` method - receives and parses peer messages
  - **Lines 107-116**: Parses 4-byte message length (big-endian)
  - **Line 118**: Receives the rest of the message
  - **Lines 128-132**: Extracts message ID
  - **Lines 140-167**: Handles different message types according to protocol

### 5. Bitfield Management (`Bitfield.rb`)

**BitTorrent Protocol Context**: Bitfields are compact representations of which pieces a peer has. If a torrent has N pieces, the bitfield is ceil(N/8) bytes long, with each bit representing whether that piece is available (1) or not (0). Bit 0 is the high bit of the first byte.

**Implementation**:
- **Lines 5-11**: Initializes bitfield as array of booleans (one per piece)
- **Lines 15-39**: `struct_to_string()` - Converts boolean array to wire format
  - **Lines 28-29**: Packs 8 booleans into each byte, with bit 7 being the first piece
- **Lines 42-61**: `set_bitfield_with_bitmap()` - Parses received bitfield message
  - **Line 50**: Uses bitwise AND to extract each bit from the bytes
- **Lines 84-92**: `set_bit()` - Updates a specific piece's availability

### 6. Multi-Threading Architecture (`Main.rb`, `Metainfo.rb:200-232`)

**BitTorrent Protocol Context**: Efficient BitTorrent clients communicate with multiple peers simultaneously to maximize download speed and redundancy.

**Implementation**:
- **Lines 200-214**: `spawn_peer_threads()` - Creates one thread per peer for concurrent communication
- **Lines 216-232**: `run_algorithm()` - Each thread executes the peer communication algorithm:
  1. Perform handshake
  2. If successful, track as "good peer"
  3. Start receiving messages

### 7. File Management (`MI_File.rb`)

**BitTorrent Protocol Context**: Torrents can contain either a single file or multiple files. In multi-file mode, the `files` key contains a list of dictionaries with `path` and `length` for each file.

**Implementation**:
- Represents individual files within a torrent
- Stores path (as array of directory components) and length
- Used by `Metainfo.rb` (lines 53-66) to handle both single and multi-file torrents

## Current Implementation Status

This implementation includes:
- ✅ BEncode encoding/decoding
- ✅ Metainfo file (.torrent) parsing
- ✅ Tracker communication (HTTP/HTTPS only, UDP not implemented)
- ✅ Peer discovery from tracker
- ✅ Peer wire protocol handshake
- ✅ Message receiving and parsing
- ✅ Bitfield management
- ✅ Multi-threaded peer communication

Not yet implemented:
- ⬜ Piece downloading and verification
- ⬜ Piece uploading (seeding)
- ⬜ File assembly from pieces
- ⬜ Rarest-first piece selection algorithm
- ⬜ UDP tracker protocol
- ⬜ DHT (Distributed Hash Table)
- ⬜ Peer Exchange (PEX)
- ⬜ Encryption

## Usage

The main entry point is `MI_Torrent/Main.rb`:

```ruby
# Specify torrent files to download
torrents = ["ubuntu_recent.torrent"]

# The client will:
# 1. Parse the .torrent file
# 2. Contact the tracker to get peer list
# 3. Connect to peers and perform handshakes
# 4. Exchange bitfield information
```

Run with:
```bash
cd MI_Torrent
ruby Main.rb
```

## Technical Details

- **Language**: Ruby
- **Peer ID**: Fixed as "MI000167890123456789" (Metainfo.rb:46)
- **Default Port**: 6881 (standard BitTorrent port)
- **Timeout**: 5 seconds for tracker requests, 10 seconds for peer connections
- **Compact Mode**: Enabled (requests compact peer list from tracker)

## Protocol References

- [BitTorrent Protocol Specification (BEP 3)](http://www.bittorrent.org/beps/bep_0003.html)
- [BEncode Specification](https://wiki.theory.org/BitTorrentSpecification#Bencoding)

## Educational Value

This implementation serves as an educational tool for understanding:
1. How peer-to-peer file sharing works at the protocol level
2. The mechanics of distributed systems and swarm intelligence
3. Network programming with TCP sockets
4. Multi-threaded application design
5. Binary protocol parsing and serialization
6. Cryptographic hashing for data integrity

Each component maps directly to a specific aspect of the BitTorrent protocol, making it an excellent resource for learning both Ruby network programming and the BitTorrent protocol specification.
