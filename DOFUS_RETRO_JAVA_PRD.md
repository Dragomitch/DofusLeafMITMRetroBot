# Product Requirements Document
## Dofus Retro Bot - Java 26 + Spring Boot Implementation

**Version:** 1.0
**Date:** 2025-11-07
**Author:** Based on analysis of Python MITM Bot implementation

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Project Overview](#2-project-overview)
3. [Dofus Retro Packet Protocol Specification](#3-dofus-retro-packet-protocol-specification)
4. [Encoding & Decoding System](#4-encoding--decoding-system)
5. [Architecture Requirements](#5-architecture-requirements)
6. [Core Components](#6-core-components)
7. [Reusability Analysis](#7-reusability-analysis)
8. [Java/Spring Boot Implementation Strategy](#8-javaspring-boot-implementation-strategy)
9. [Technical Specifications](#9-technical-specifications)
10. [Implementation Roadmap](#10-implementation-roadmap)

---

## 1. Executive Summary

### 1.1 Purpose
This document specifies requirements for recreating a Dofus Retro MITM (Man-in-the-Middle) bot system in Java 26 with Spring Boot, based on an existing Python implementation. The primary focus is on **packet decoding**, understanding packet structures, and their functionality for reuse in automation tasks.

### 1.2 Goals
- **Intercept and decode** Dofus Retro game packets in real-time
- **Understand packet structures** for game state management
- **Implement pathfinding** on hexagonal grid maps
- **Automate character actions** (movement, combat, harvesting)
- **Provide extensible architecture** for future enhancements
- **Use modern Java technologies** (Java 26, Spring Boot, Netty, JavaFX)

### 1.3 Key Success Metrics
- Successful packet interception with <50ms latency
- 100% packet decoding accuracy for documented packet types
- Pathfinding performance: <100ms for typical 15x32 maps
- Support for multi-character bot management
- Web-based monitoring dashboard

---

## 2. Project Overview

### 2.1 Background
Dofus Retro is a tactical MMORPG using a **text-based protocol** over TCP. The existing Python implementation uses Frida hooks for MITM proxying, demonstrating successful packet interception and automation capabilities.

### 2.2 Current Python Implementation Structure
```
DofusLeafMITMRetroBot/
├── mitm.py                    # MITM proxy server (Frida-based)
├── protocol/
│   └── packet_gestion.py      # Packet routing and handling
├── character/
│   ├── character.py           # Character state model
│   ├── spell.py               # Spell management
│   ├── path_finding.py        # A* pathfinding algorithm
│   ├── deplacement.py         # Movement execution
│   └── job.py                 # Harvesting automation
├── map/
│   ├── map.py                 # Map loading & SWF decryption
│   ├── cell.py                # Hexagonal cell representation
│   ├── map_frame.py           # Entity & map state management
│   ├── combat.py              # Combat AI
│   └── contants.py            # Map coordinate mappings (8568 lines)
├── entity/
│   ├── entity.py              # Base entity class
│   └── player.py              # Player entities
├── interface/
│   └── main_interface.py      # Tkinter GUI
└── resource/
    ├── spells.xml             # Spell database (795KB)
    ├── Recolte.txt            # Harvestable resource types
    ├── hash.py                # Encoding/decoding utilities
    └── maps/                  # Encrypted SWF map files
```

### 2.3 Technology Stack Comparison

| Component | Python Implementation | Java Implementation |
|-----------|----------------------|---------------------|
| **Networking** | socket + threading | Netty (async I/O) |
| **MITM Proxy** | Fritm (Frida hooks) | Netty TCP Proxy / Java Agent |
| **GUI** | Tkinter | JavaFX / Web UI (React + WebSocket) |
| **Pathfinding** | NumPy + heapq | JGraphT / Custom A* |
| **Data Parsing** | String manipulation | Jackson (JSON), JAXB (XML) |
| **SWF Parsing** | yaswfp | JSWIFF / Pre-extracted JSON |
| **Database** | None | PostgreSQL + Redis (recommended) |
| **Framework** | None | Spring Boot 3.x |

---

## 3. Dofus Retro Packet Protocol Specification

### 3.1 Protocol Fundamentals

**Transport Layer:**
- Protocol: TCP
- Default Port: 443 (game server)
- Encoding: ASCII text-based
- Delimiter: `\x00` (null character) terminates each packet

**Packet Structure:**
```
[HEADER][DATA]\x00
```
- **HEADER**: 2-3 character identifier (e.g., "GA", "GM", "ASK")
- **DATA**: Variable-length payload with structured delimiters

**Delimiter Hierarchy:**
```
| (pipe)          # Primary field separator
; (semicolon)     # Sub-field separator
, (comma)         # Nested value separator
~ (tilde)         # Special separator (spells, items)
```

### 3.2 Complete Packet Type Reference

#### 3.2.1 Authentication & Character Packets

| Packet ID | Direction | Purpose | Structure | Example |
|-----------|-----------|---------|-----------|---------|
| **HC** | Server→Client | Connection key | `HC{key}` | `HC8f7a3b...` |
| **ASK** | Server→Client | Character info | `ASK\|{id}\|{name}\|{lvl}\|{class}\|{sex}\|{gfx}` | `ASK\|12345\|PlayerName\|50\|3\|0\|10` |
| **As** | Server→Client | Character stats | `As{field1}\|{field2}\|...\|{field19}` | See detailed structure below |
| **SL** | Server→Client | Spell list | `SL{id}~{lvl};{id}~{lvl};...` | `SL161~5;163~4;165~3` |

**As Packet (Character Stats) - Detailed Structure:**
```
Position | Field | Sub-fields (comma-separated) | Description
---------|-------|----------------------------|-------------
0        | XP    | current,min,max            | Experience points
1        | Kamas | value                      | In-game currency
2        | SpellPts | points                  | Available spell points
3        | CapitalPts | points                | Available stat points
4        | AlignmentSide | value              | Faction (0=neutral, 1=bonta, 2=brakmar)
5        | HP    | current,max                | Hit points
6        | Energy | current,max               | Energy
7        | Initiative | base,equip,gift,boost,total | Initiative stat
8        | Prospecting | base,equip,gift,boost,total | Prospecting stat
9        | PA    | base,equip,gift,boost,total | Action Points
10       | PM    | base,equip,gift,boost,total | Movement Points
11       | Strength | base,equip,gift,boost | Strength characteristic
12       | Vitality | base,equip,gift,boost | Vitality characteristic
13       | Wisdom | base,equip,gift,boost   | Wisdom characteristic
14       | Chance | base,equip,gift,boost   | Chance characteristic
15       | Agility | base,equip,gift,boost  | Agility characteristic
16       | Intelligence | base,equip,gift,boost | Intelligence characteristic
17       | Range | base,equip,gift,boost    | Spell range (PO)
18       | SummonLimit | base,equip,gift,boost | Max summons
19       | DamageReflect | value              | Damage reflection
```

**Example As Packet:**
```
As1234567,1000000,1500000|5000|3|12|0|450,500|8000,10000|100,20,0,0,120|50,10,0,0,60|6,0,0,0,6|3,0,0,0,3|100,20,0,0|80,15,0,0|90,10,0,0|70,5,0,0|85,8,0,0|75,12,0,0|5,1,0,0|1,0,0,0|0
```

#### 3.2.2 Map Packets

| Packet ID | Direction | Purpose | Structure | Example |
|-----------|-----------|---------|-----------|---------|
| **GDM** | Server→Client | Load map | `GDM\|{mapid}\|{date}\|{key}` | `GDM\|8453\|0511192017\|4A7B2E...` |
| **GM** | Server→Client | Map entities | `GM\|[+/-]{data}` | See detailed structure below |
| **GDF** | Server→Client | Interactive objects | `GDF\|{cellid};{actionid};{state}\|...` | `GDF\|109;8;1\|234;8;1` |

**GDM Packet (Load Map) Details:**
- **mapid**: Unique map identifier (e.g., 8453)
- **date**: Map version timestamp (format: MMDDYYYYHH)
- **key**: Hex-encoded XOR decryption key for SWF file

**GM Packet (Map Entities) Structure:**
```
GM|[+]{cell};{dir};{isOnMount};{id};{name};{gfxid};{title};{color1};{color2};{color3};{accessories};{seller};{guildName};{guildEmblem};{alignmentSide};{level};{aura}[,{emote}]

Example:
GM|+234;1;0;12345;PlayerName;10;;;-1;-1;-1;;;;0;50;;
```

**Entity Data Fields:**
- **cell**: Cell ID (0-479 for 15x32 map)
- **dir**: Direction (0-7)
- **isOnMount**: 0=walking, 1=mounted
- **id**: Entity unique ID
- **name**: Entity name (blank for monsters)
- **gfxid**: Graphics template ID
- **title**: Title ID (optional)
- **color1/2/3**: RGB color customization (-1 = default)
- **accessories**: Comma-separated item IDs
- **seller**: 1 if merchant mode
- **guildName**: Guild name
- **guildEmblem**: Guild emblem data
- **alignmentSide**: 0=neutral, 1=bonta, 2=brakmar
- **level**: Character/monster level
- **aura**: PvP aura level
- **emote**: Active emote ID (optional)

**GDF Packet (Interactive Objects):**
```
GDF|109;8;1|234;8;1|156;8;0

Fields per object:
- cellid: Cell containing resource
- actionid: Action type (8=harvest, 4=door, etc.)
- state: 1=available, 0=depleted/used
```

#### 3.2.3 Movement Packets

| Packet ID | Direction | Purpose | Structure | Example |
|-----------|-----------|---------|-----------|---------|
| **GA001** | Client→Server | Move character | `GA001{encoded_path}` | `GA001nbRobTocU` |
| **GKK** | Client→Server | Confirm arrival | `GKK0` | `GKK0` |
| **GA** | Server→Client | Entity movement | `GA0;{action};{entityid};{args}` | `GA0;1;12345;abcdefgh` |

**Path Encoding Format:**
```
{direction}{cell1}{cell2}...

Where:
- direction: Single character (base-64 encoded, 0-7)
  0=E, 1=SE, 2=S, 3=SW, 4=W, 5=NW, 6=N, 7=NE
- cell: 2 characters (base-64 encoded cell ID)
- Multiple cells grouped by direction

Example: nbRobT
- n = direction 5 (NW)
- bR = cell 109
- ob = cell 26
- T = cell 51
```

#### 3.2.4 Combat Packets

| Packet ID | Direction | Purpose | Structure | Example |
|-----------|-----------|---------|-----------|---------|
| **GIC** | Server→Client | Enter combat | `GIC\|{entityid};{cell};...\|...` | See below |
| **GTS** | Server→Client | Turn start | `GTS{entityid}\|{duration}` | `GTS12345\|30000` |
| **GTM** | Server→Client | Entity stats update | `GTM\|{id};{alive};{hp};{pa};{pm};{cell};...` | `GTM\|12345;1;450;6;3;234` |
| **GA300** | Client→Server | Cast spell | `GA300{spellid};{targetcell}` | `GA300161;234` |
| **Gt** | Client→Server | End turn | `Gt` | `Gt` |
| **GE** | Server→Client | End combat | `GE{duration}` | `GE12345` |

**GIC Packet (Combat Start) Detailed:**
```
GIC|{id1};{cell1};{state1};{duration1}|{id2};{cell2};{state2};{duration2}|...

Fields per entity:
- id: Entity ID
- cell: Starting cell position
- state: 0=alive, 1=dead, 2=left combat
- duration: Time limit for this entity's turn (milliseconds)
```

**GTM Packet (Turn Stats) Detailed:**
```
GTM|{id};{alive};{hp};{pa};{pm};{cell};{??};{??}

Fields:
- id: Entity ID
- alive: 0=dead, 1=alive
- hp: Current hit points
- pa: Current action points
- pm: Current movement points
- cell: Current cell ID
```

#### 3.2.5 Action Packets

| Packet ID | Direction | Purpose | Structure | Example |
|-----------|-----------|---------|-----------|---------|
| **GA500** | Client→Server | Harvest resource | `GA500{cellid};{duration}` | `GA500109;7` |
| **GA;0 / GAS / GAF** | Server→Client | Action confirmation | `GA;{result};{actionid};...` | `GA;0;1;12345` |

**Harvest Action Types (from Recolte.txt):**
```
Action ID | French Term | English | Resource Types
----------|-------------|---------|----------------
8         | Couper      | Cut     | Trees (Frene, Chene, If, Ebene, Bombu, Oliviolet)
8         | Faucher     | Harvest | Crops (Ble, Orge, Avoine, Houblon, Lin, Chanvre, Seigle, Riz, Malt)
8         | Collecter   | Mine    | Ores (Fer, Cuivre, Bronze, Kobalte, Manganese, Etain, Silicate, Or, Bauxite, Obsidienne, Dolomite)
8         | Cueillir    | Pick    | Herbs (Trefle, Menthe, Orchidee, Edelweiss, Pandouille)
```

#### 3.2.6 System Packets

| Packet ID | Direction | Purpose | Structure |
|-----------|-----------|---------|-----------|
| **BAT** | Server→Client | Start turn timer | `BAT{time_ms}` |
| **BN** | Server→Client | Chat message | `BN{message}` |
| **cC** | Server→Client | Channel subscription | `cC+{channels}` |

### 3.3 Packet Flow Diagrams

#### 3.3.1 Login Flow
```
Client                    MITM Proxy              Server
  |                            |                      |
  |--[CONNECT 127.0.0.1:443]-->|                      |
  |<---[HTTP/1.0 200 OK]-------|                      |
  |                            |---[Connect Real]---->|
  |<---[HC{key}]---------------|<--[HC{key}]----------|
  |---[Login Credentials]----->|---[Forward]--------->|
  |<---[ASK|...]---------------|<--[ASK|...]----------|
  |<---[As...]-----------------|<--[As...]------------|
  |<---[SL...]-----------------|<--[SL...]------------|
```

#### 3.3.2 Map Change Flow
```
Client                    MITM Proxy              Server
  |                            |                      |
  |---[Change Map Action]----->|---[Forward]--------->|
  |<---[GDM|mapid|date|key]----|<--[GDM|...]----------|
  |     [Proxy reads packet]   |                      |
  |     [Loads SWF file]       |                      |
  |     [Decrypts map data]    |                      |
  |<---[GM|+entities...]-------|<--[GM|...]-----------|
  |     [Parses entity data]   |                      |
  |<---[GDF|resources...]------|<--[GDF|...]----------|
  |     [Updates interactive]  |                      |
```

#### 3.3.3 Movement Flow
```
Client                    Bot Logic               Server
  |                            |                      |
  |     [User clicks cell]     |                      |
  |     [Calculate path]       |                      |
  |     [Encode path]          |                      |
  |---[GA001{path}]----------->|---[Forward]--------->|
  |     [Wait for timing]      |                      |
  |<---[GA0;1;id;...]----------|<--[GA0;...]----------|
  |     [Update position]      |                      |
  |---[GKK0]------------------>|---[Forward]--------->|
```

#### 3.3.4 Combat Flow
```
Bot                        Proxy/Logic             Server
  |                            |                      |
  |<---[GIC|...]---------------|<--[Enter Combat]-----|
  |     [Parse positions]      |                      |
  |<---[GTS{myid}|...]---------|<--[Your Turn]--------|
  |     [AI: Find target]      |                      |
  |     [AI: Decide action]    |                      |
  |---[GA300{spell};{cell}]--->|---[Cast Spell]------>|
  |<---[GTM|...]---------------|<--[Stats Update]-----|
  |     [Repeat for spells]    |                      |
  |---[Gt]-------------------->|---[End Turn]-------->|
  |<---[GTS{enemy}|...]--------|<--[Enemy Turn]-------|
  |     [Wait for turn]        |                      |
```

---

## 4. Encoding & Decoding System

### 4.1 Base-64 Encoding (Custom Alphabet)

**Alphabet Definition:**
```
abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_
Index:  0-25 (a-z), 26-51 (A-Z), 52-61 (0-9), 62 (-), 63 (_)
```

### 4.2 Cell ID Encoding/Decoding

#### Decode Cell ID from 2-character Hash
```java
public static int decodeCellId(String hash) {
    char char1 = hash.charAt(0);
    char char2 = hash.charAt(1);

    int code1 = ALPHABET.indexOf(char1) * 64;
    int code2 = ALPHABET.indexOf(char2);

    return code1 + code2;
}

// Example: "bR" -> 1*64 + 51 = 115
// b = index 1, R = index 51
```

#### Encode Cell ID to 2-character Hash
```java
public static String encodeCellId(int cellId) {
    int charCode2 = cellId % 64;
    int charCode1 = (cellId - charCode2) / 64;

    return "" + ALPHABET.charAt(charCode1) + ALPHABET.charAt(charCode2);
}

// Example: 115 -> "bR"
// 115 / 64 = 1 (char1 = 'b')
// 115 % 64 = 51 (char2 = 'R')
```

### 4.3 Path Encoding (Direction + Cells)

#### Encode Movement Path
```java
public static String encodeDirection(int direction) {
    return "" + ALPHABET.charAt(direction);
}

public static String encodePath(List<Point> path, int mapWidth) {
    StringBuilder result = new StringBuilder();
    int lastDirection = -1;
    Point lastCell = null;

    for (int i = 1; i < path.size(); i++) {
        Point current = path.get(i);
        int direction = findDirection(path.get(i-1), current);

        if (i == 1) {
            lastDirection = direction;
        }

        if (direction != lastDirection) {
            int cellId = pointToCellId(lastCell, mapWidth);
            result.append(encodeCellAndDirection(cellId, lastDirection));
            lastDirection = direction;
        }

        lastCell = current;
    }

    // Add final segment
    int cellId = pointToCellId(lastCell, mapWidth);
    result.append(encodeCellAndDirection(cellId, lastDirection));

    return result.toString();
}

public static String encodeCellAndDirection(int cellId, int direction) {
    return encodeDirection(direction) + encodeCellId(cellId);
}

// Example: Path [(8,22), (8,23), (8,24)] moving South (direction 2)
// Result: "2bRobT"
// 2 = direction, bR = cell 109, ob = cell 110, T = cell 111
```

#### Decode Movement Path
```java
public static List<PathSegment> decodePath(String encodedPath) {
    List<PathSegment> segments = new ArrayList<>();

    for (int i = 0; i < encodedPath.length(); i += 3) {
        int direction = ALPHABET.indexOf(encodedPath.charAt(i));
        String cellHash = encodedPath.substring(i+1, i+3);
        int cellId = decodeCellId(cellHash);

        segments.add(new PathSegment(direction, cellId));
    }

    return segments;
}

class PathSegment {
    int direction;
    int cellId;
}
```

### 4.4 Map Data Decryption

#### XOR Decryption Algorithm
```java
public static String decryptMapData(String rawData, String rawKey) {
    // Step 1: URL decode and convert hex key to string
    String key = urlDecode(hexToString(rawKey));

    // Step 2: Calculate checksum
    int checksum = 0;
    for (char c : key.toCharArray()) {
        checksum += (c & 0xF);
    }
    checksum = Integer.parseInt(HEX_CHARS[checksum & 0xF] + "", 16) * 2;

    // Step 3: XOR decrypt
    StringBuilder data = new StringBuilder();
    int keyLength = key.length();

    for (int i = 0; i < rawData.length(); i += 2) {
        String hexByte = rawData.substring(i, i + 2);
        int encryptedByte = Integer.parseInt(hexByte, 16);
        int keyByte = key.charAt((i / 2 + checksum) % keyLength);

        data.append((char)(encryptedByte ^ keyByte));
    }

    return data.toString();
}

private static String hexToString(String hex) {
    StringBuilder result = new StringBuilder();
    for (int i = 0; i < hex.length(); i += 2) {
        int charCode = Integer.parseInt(hex.substring(i, i+2), 16);
        result.append((char)charCode);
    }
    return result.toString();
}

// Example:
// rawData = "4A7B2E..." (hex-encoded encrypted cell data)
// rawKey = "3F4A8B..." (hex-encoded XOR key)
// Output: "eaaaHabiaa..." (10 chars per cell * 480 cells)
```

### 4.5 Cell Data Decoding

Each cell is represented by 10 characters in the decrypted map data.

#### Cell Structure
```java
public class Cell {
    boolean isActive;      // Can walk on it
    boolean isInteractive; // Can interact (harvest, door, etc.)
    boolean lineOfSight;   // Can cast spells through it
    int layerGroundRot;    // Ground rotation
    int groundLevel;       // Height level
    int movement;          // Movement type
    int layerGroundNum;    // Ground sprite ID
    int layerObject1Num;   // Object layer 1 sprite ID
    int layerObject2Num;   // Object layer 2 sprite ID
}

private static final String ZKARRAY =
    "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_";

public static Cell decodeCell(String rawCell, int cellId) {
    int[] cd = new int[10];
    for (int i = 0; i < 10; i++) {
        cd[i] = ZKARRAY.indexOf(rawCell.charAt(i));
    }

    Cell cell = new Cell();
    cell.cellId = cellId;

    // Walkability check
    if (cd[2] == 0 || cd[0] == 1 || (cd[0] == 33 && cd[2] == 1)) {
        cell.isActive = false;
    } else {
        cell.isActive = ((cd[0] & 32) >> 5) != 0;
    }

    cell.isInteractive = ((cd[7] & 2) >> 1) != 0;
    cell.lineOfSight = (cd[0] & 1) == 1;
    cell.layerGroundRot = (cd[1] & 48) >> 4;
    cell.groundLevel = cd[1] & 15;
    cell.movement = (cd[2] & 56) >> 3;
    cell.layerGroundNum = ((cd[0] & 24) << 6) + ((cd[2] & 7) << 6) + cd[3];
    cell.layerObject1Num = ((cd[0] & 4) << 11) + ((cd[4] & 1) << 12) + (cd[5] << 6) + cd[6];
    cell.layerObject2Num = ((cd[0] & 2) << 12) + ((cd[7] & 1) << 12) + (cd[8] << 6) + cd[9];

    return cell;
}

// Example: rawCell = "eaaaHabiaa"
// cd = [4, 0, 0, 0, 7, 0, 1, 8, 0, 0]
// Result: Cell(isActive=true, isInteractive=false, ...)
```

### 4.6 IP Address Encryption/Decryption

Dofus Retro uses a custom IP encoding for server addresses.

#### Decrypt IP Address
```java
public static String decryptIP(String packet) {
    StringBuilder ip = new StringBuilder();

    for (int i = 0; i < 8; i += 2) {
        int first = packet.charAt(i) - 48;
        int second = packet.charAt(i + 1) - 48;

        if (i != 0) {
            ip.append(".");
        }

        ip.append((((first & 15) << 4) | (second & 15)));
    }

    return ip.toString();
}

// Example: "7?000001" -> "127.0.0.1"
```

### 4.7 Password Encryption

```java
public static String encryptPassword(String password, String key) {
    StringBuilder encrypted = new StringBuilder("#1");

    for (int i = 0; i < password.length(); i++) {
        char ch = password.charAt(i);
        char ch2 = key.charAt(i);

        int num2 = ch / 16;
        int num3 = ch % 16;
        int index = (num2 + ch2) % ALPHABET.length();
        int num5 = (num3 + ch2) % ALPHABET.length();

        encrypted.append(ALPHABET.charAt(index))
                 .append(ALPHABET.charAt(num5));
    }

    return encrypted.toString();
}

// Example: password="test", key="abcd"
// Result: "#1..." (encrypted version)
```

---

## 5. Architecture Requirements

### 5.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Spring Boot Application                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐       │
│  │   Web API     │  │   WebSocket   │  │   JavaFX UI   │       │
│  │   (REST)      │  │   (Real-time) │  │   (Desktop)   │       │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘       │
│          │                   │                   │               │
│          └───────────────────┴───────────────────┘               │
│                              │                                   │
│  ┌───────────────────────────┴───────────────────────────┐     │
│  │              Bot Management Service                     │     │
│  │  - Multi-character management                           │     │
│  │  - State synchronization                                │     │
│  │  - Action scheduling                                    │     │
│  └───────────────────────────┬───────────────────────────┘     │
│                              │                                   │
│  ┌───────────────┬───────────┴───────────┬───────────────┐     │
│  │               │                       │               │     │
│  │  ┌────────────▼──────────┐  ┌────────▼──────────┐  ┌────┐  │
│  │  │   Packet Processor    │  │  AI Engine        │  │ DB │  │
│  │  │  - Packet routing     │  │  - Pathfinding    │  │    │  │
│  │  │  - State updates      │  │  - Combat AI      │  │    │  │
│  │  └────────────┬──────────┘  │  - Harvesting AI  │  │    │  │
│  │               │              └───────────────────┘  └────┘  │
│  │  ┌────────────▼──────────┐                                  │
│  │  │   Character State     │                                  │
│  │  │  - Character model    │                                  │
│  │  │  - Map state          │                                  │
│  │  │  - Entity tracking    │                                  │
│  │  └───────────────────────┘                                  │
│  │                                                              │
└──┼──────────────────────────────────────────────────────────────┘
   │
   │  ┌───────────────────────────────────────────────────────┐
   │  │              Netty TCP Proxy (MITM Layer)              │
   │  │                                                         │
   │  │  ┌─────────────┐       ┌──────────────┐              │
   │  │  │   Client    │◄─────►│ Proxy Server │              │
   │  │  │  Handler    │       │  (Port 6555) │              │
   │  │  └─────────────┘       └──────┬───────┘              │
   │  │                               │                       │
   │  │  ┌─────────────┐       ┌──────▼───────┐              │
   │  │  │   Server    │◄─────►│ Game Server  │              │
   │  │  │  Handler    │       │  Connector   │              │
   │  │  └─────────────┘       └──────────────┘              │
   │  └───────────────────────────────────────────────────────┘
   │                          ▲           ▲
   │                          │           │
   └──────────────────────────┘           │
                                          │
                              ┌───────────┴──────────┐
                              │   Dofus Retro        │
                              │   Game Server        │
                              └──────────────────────┘
```

### 5.2 Component Responsibilities

#### 5.2.1 Netty TCP Proxy Layer
- **Purpose**: Intercept all TCP traffic between client and server
- **Responsibilities**:
  - Accept client connections on localhost:6555
  - Forward packets to real game server
  - Decode incoming packets (split by `\x00`)
  - Pass packets to Packet Processor
  - Inject bot-generated packets
- **Technology**: Netty 4.x (async, event-driven I/O)

#### 5.2.2 Packet Processor
- **Purpose**: Route and handle all packet types
- **Responsibilities**:
  - Parse packet headers and data
  - Route to appropriate handler (Strategy Pattern)
  - Update Character State
  - Trigger AI actions
  - Validate packet integrity
- **Design**: `@PacketHandler` annotation-based routing

#### 5.2.3 Character State Manager
- **Purpose**: Maintain complete game state
- **Responsibilities**:
  - Character stats (HP, PA, PM, stats)
  - Spell inventory
  - Current map and cell position
  - Entity tracking (players, monsters, NPCs)
  - Interactive object states
- **Persistence**: Redis (in-memory cache) + PostgreSQL (permanent storage)

#### 5.2.4 AI Engine
- **Purpose**: Automated decision-making
- **Components**:
  - **Pathfinding Service**: A* algorithm on hexagonal grid
  - **Combat AI**: Target selection, spell casting, positioning
  - **Harvesting AI**: Resource detection, route planning
  - **Script Engine**: Custom behavior scripting
- **Technology**: Behavior Trees, State Machines

#### 5.2.5 Bot Management Service
- **Purpose**: Orchestrate multiple bot instances
- **Responsibilities**:
  - Start/stop bots
  - Schedule tasks
  - Multi-character coordination
  - Error recovery
  - Performance monitoring
- **Technology**: Spring `@Async`, `CompletableFuture`, `ExecutorService`

#### 5.2.6 Web API & UI
- **Purpose**: User interface and monitoring
- **APIs**:
  - RESTful API for bot control
  - WebSocket for real-time updates
  - JavaFX desktop application (optional)
- **Frontend**: React + TypeScript (web), JavaFX (desktop)

---

## 6. Core Components

### 6.1 Packet Processing System

#### 6.1.1 Packet Handler Interface
```java
@FunctionalInterface
public interface PacketHandler {
    void handle(PacketContext context, String data);
}

public class PacketContext {
    private final Channel channel;
    private final CharacterState character;
    private final PacketDirection direction;
    // getters, setters
}

public enum PacketDirection {
    CLIENT_TO_SERVER,
    SERVER_TO_CLIENT
}
```

#### 6.1.2 Packet Router
```java
@Component
public class PacketRouter {
    private final Map<String, PacketHandler> handlers = new HashMap<>();

    @PostConstruct
    public void registerHandlers() {
        handlers.put("ASK", this::handleCharacterInfo);
        handlers.put("As", this::handleCharacterStats);
        handlers.put("SL", this::handleSpellList);
        handlers.put("GDM", this::handleMapData);
        handlers.put("GM", this::handleMapEntities);
        handlers.put("GDF", this::handleInteractiveObjects);
        handlers.put("GA", this::handleGameAction);
        handlers.put("GIC", this::handleCombatStart);
        handlers.put("GTS", this::handleTurnStart);
        handlers.put("GTM", this::handleTurnStats);
        handlers.put("GE", this::handleCombatEnd);
    }

    public void routePacket(PacketContext context, String packet) {
        if (packet.isEmpty()) return;

        String header = extractHeader(packet);
        String data = packet.substring(header.length());

        PacketHandler handler = handlers.get(header);
        if (handler != null) {
            handler.handle(context, data);
        } else {
            log.warn("No handler for packet: {}", header);
        }
    }

    private String extractHeader(String packet) {
        if (packet.length() >= 3 && Character.isUpperCase(packet.charAt(2))) {
            return packet.substring(0, 3);
        }
        return packet.substring(0, 2);
    }
}
```

#### 6.1.3 Example Handlers
```java
@Service
public class CharacterPacketHandler {

    @Autowired
    private CharacterStateRepository characterStateRepo;

    public void handleCharacterInfo(PacketContext ctx, String data) {
        // ASK|{id}|{name}|{lvl}|{class}|{sex}|{gfx}
        String[] fields = data.substring(1).split("\\|");

        CharacterState character = ctx.getCharacter();
        character.setId(Long.parseLong(fields[1]));
        character.setName(fields[2]);
        character.setLevel(Integer.parseInt(fields[3]));
        character.setClassId(Integer.parseInt(fields[4]));
        character.setSex(Integer.parseInt(fields[5]));
        character.setGfxId(Integer.parseInt(fields[6]));

        characterStateRepo.save(character);
    }

    public void handleCharacterStats(PacketContext ctx, String data) {
        // As{data}
        String[] fields = data.split("\\|");
        CharacterState character = ctx.getCharacter();

        // XP
        String[] xp = fields[0].split(",");
        character.setExperience(Long.parseLong(xp[0]));
        character.setExperienceMin(Long.parseLong(xp[1]));
        character.setExperienceMax(Long.parseLong(xp[2]));

        // Kamas
        character.setKamas(Long.parseLong(fields[1]));

        // Spell points
        character.setSpellPoints(Integer.parseInt(fields[2]));

        // HP
        String[] hp = fields[5].split(",");
        character.setCurrentHP(Integer.parseInt(hp[0]));
        character.setMaxHP(Integer.parseInt(hp[1]));

        // PA/PM
        String[] pa = fields[9].split(",");
        character.setActionPoints(Integer.parseInt(pa[4])); // Total

        String[] pm = fields[10].split(",");
        character.setMovementPoints(Integer.parseInt(pm[4])); // Total

        // Stats (Strength, Vitality, Wisdom, Chance, Agility, Intelligence)
        character.setStrength(parseStat(fields[11]));
        character.setVitality(parseStat(fields[12]));
        character.setWisdom(parseStat(fields[13]));
        character.setChance(parseStat(fields[14]));
        character.setAgility(parseStat(fields[15]));
        character.setIntelligence(parseStat(fields[16]));

        characterStateRepo.save(character);
    }

    private int parseStat(String statField) {
        String[] parts = statField.split(",");
        return Integer.parseInt(parts[0]) + Integer.parseInt(parts[1]) +
               Integer.parseInt(parts[2]) + Integer.parseInt(parts[3]);
    }
}
```

### 6.2 Map & Pathfinding System

#### 6.2.1 Map Model
```java
@Entity
public class GameMap {
    @Id
    private Long mapId;

    private String mapDate;
    private String decryptionKey;
    private int width;
    private int height;
    private int posX;
    private int posY;

    @OneToMany(mappedBy = "map", cascade = CascadeType.ALL)
    private List<Cell> cells = new ArrayList<>();

    @Transient
    private List<Entity> entities = new ArrayList<>();

    @Transient
    private List<InteractiveObject> interactiveObjects = new ArrayList<>();

    // Getters, setters
}

@Entity
public class Cell {
    @Id
    @GeneratedValue
    private Long id;

    private int cellId;
    private boolean isActive;
    private boolean isInteractive;
    private boolean lineOfSight;
    private int groundLevel;
    private int movement;

    @ManyToOne
    @JoinColumn(name = "map_id")
    private GameMap map;

    @Transient
    private List<Entity> entities = new ArrayList<>();

    // Getters, setters

    public boolean isWalkable() {
        return isActive && entities.stream()
            .noneMatch(e -> e.isBlocking());
    }
}
```

#### 6.2.2 Pathfinding Service
```java
@Service
public class PathfindingService {

    private static final int[] DIRECTIONS = {0, 1, 2, 3, 4, 5, 6, 7};
    // E, SE, S, SW, W, NW, N, NE

    public List<Point> findPath(GameMap map, Point start, Point goal, boolean combatMode) {
        int width = map.getWidth();
        int height = map.getHeight();

        // Convert map to 2D array
        int[][] grid = new int[width][height];
        for (Cell cell : map.getCells()) {
            Point p = cellIdToPoint(cell.getCellId(), width);
            grid[p.x][p.y] = cell.isWalkable() ? 0 : 1;
        }

        return astar(grid, start, goal, combatMode);
    }

    private List<Point> astar(int[][] grid, Point start, Point goal, boolean combatMode) {
        PriorityQueue<Node> openSet = new PriorityQueue<>(Comparator.comparingDouble(n -> n.fScore));
        Set<Point> closedSet = new HashSet<>();
        Map<Point, Point> cameFrom = new HashMap<>();
        Map<Point, Double> gScore = new HashMap<>();
        Map<Point, Double> fScore = new HashMap<>();

        gScore.put(start, 0.0);
        fScore.put(start, heuristic(start, goal));
        openSet.add(new Node(start, fScore.get(start)));

        while (!openSet.isEmpty()) {
            Node current = openSet.poll();

            if (current.point.equals(goal)) {
                return reconstructPath(cameFrom, current.point);
            }

            closedSet.add(current.point);

            for (Point neighbor : getNeighbors(current.point, grid, combatMode)) {
                if (closedSet.contains(neighbor)) continue;

                double tentativeGScore = gScore.get(current.point) +
                    heuristic(current.point, neighbor);

                if (!gScore.containsKey(neighbor) || tentativeGScore < gScore.get(neighbor)) {
                    cameFrom.put(neighbor, current.point);
                    gScore.put(neighbor, tentativeGScore);
                    double f = tentativeGScore + heuristic(neighbor, goal);
                    fScore.put(neighbor, f);
                    openSet.add(new Node(neighbor, f));
                }
            }
        }

        return Collections.emptyList(); // No path found
    }

    private List<Point> getNeighbors(Point p, int[][] grid, boolean combatMode) {
        List<Point> neighbors = new ArrayList<>();

        int[][] offsets;
        if (combatMode) {
            // Diagonal only
            offsets = (p.y % 2 == 0) ?
                new int[][]{{0,1}, {0,-1}, {1,1}, {1,-1}} :
                new int[][]{{0,1}, {0,-1}, {-1,1}, {-1,-1}};
        } else {
            // All directions + 2-cell vertical jumps
            offsets = (p.y % 2 == 0) ?
                new int[][]{{0,1}, {0,-1}, {1,0}, {-1,0}, {1,1}, {1,-1}, {-1,1}, {-1,-1}, {0,2}, {0,-2}} :
                new int[][]{{0,1}, {0,-1}, {1,0}, {-1,0}, {-1,1}, {-1,-1}, {1,1}, {1,-1}, {0,2}, {0,-2}};
        }

        for (int[] offset : offsets) {
            int nx = p.x + offset[0];
            int ny = p.y + offset[1];

            if (nx >= 0 && nx < grid.length && ny >= 0 && ny < grid[0].length) {
                if (grid[nx][ny] == 0) { // Walkable
                    neighbors.add(new Point(nx, ny));
                }
            }
        }

        return neighbors;
    }

    private double heuristic(Point a, Point b) {
        double dx = b.x - a.x;
        double dy = b.y - a.y;
        return Math.sqrt(dx * dx + dy * dy);
    }

    private List<Point> reconstructPath(Map<Point, Point> cameFrom, Point current) {
        List<Point> path = new ArrayList<>();
        path.add(current);

        while (cameFrom.containsKey(current)) {
            current = cameFrom.get(current);
            path.add(0, current);
        }

        return path;
    }

    public Point cellIdToPoint(int cellId, int width) {
        int posY = (cellId / ((width * 2) - 1)) * 2;
        if ((cellId % ((width * 2) - 1)) >= width) {
            posY += 1;
        }

        int posX;
        if (cellId > (width - 1) * 2) {
            posX = (cellId + (posY / 2)) % width + 1;
        } else {
            posX = cellId % width + 1;
        }

        return new Point(posX - 1, posY);
    }

    public int pointToCellId(Point p, int width) {
        int sous = p.y / 2;
        return (p.y * width) + p.x - sous;
    }

    static class Node {
        Point point;
        double fScore;

        Node(Point point, double fScore) {
            this.point = point;
            this.fScore = fScore;
        }
    }
}
```

#### 6.2.3 Path Encoding Service
```java
@Service
public class PathEncodingService {

    private static final String ALPHABET =
        "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_";

    public String encodePath(List<Point> path, int mapWidth) {
        if (path.size() < 2) return "";

        StringBuilder result = new StringBuilder();
        int lastDirection = -1;
        Point lastCell = null;

        for (int i = 1; i < path.size(); i++) {
            Point current = path.get(i);
            int direction = findDirection(path.get(i-1), current);

            if (i == 1) {
                lastDirection = direction;
            }

            if (direction != lastDirection) {
                int cellId = pointToCellId(lastCell, mapWidth);
                result.append(encodeCellAndDirection(cellId, lastDirection));
                lastDirection = direction;
            }

            lastCell = current;
        }

        // Add final segment
        int cellId = pointToCellId(lastCell, mapWidth);
        result.append(encodeCellAndDirection(cellId, lastDirection));

        return result.toString();
    }

    private int findDirection(Point start, Point end) {
        Map<String, Integer> dirs = Map.of(
            "e", 0, "se", 1, "s", 2, "sw", 3,
            "w", 4, "nw", 5, "n", 6, "ne", 7
        );

        StringBuilder dir = new StringBuilder();

        boolean startPair = (start.y % 2 == 0);
        boolean endPair = (end.y % 2 == 0);

        // North or South
        if (start.y > end.y) {
            dir.append('n');
        } else if (start.y < end.y) {
            dir.append('s');
        }

        // East or West
        if (dir.length() == 0) {
            if (start.x < end.x) {
                dir.append('e');
            } else if (start.x > end.x) {
                dir.append('w');
            }
        } else {
            if (startPair && !endPair) {
                if (start.x == end.x) {
                    dir.append('e');
                } else if (start.x > end.x) {
                    dir.append('w');
                }
            } else if (!startPair && endPair) {
                if (start.x == end.x) {
                    dir.append('w');
                } else if (start.x < end.x) {
                    dir.append('e');
                }
            }
        }

        return dirs.get(dir.toString());
    }

    private String encodeCellAndDirection(int cellId, int direction) {
        int charCode2 = cellId % 64;
        int charCode1 = (cellId - charCode2) / 64;

        return "" + ALPHABET.charAt(direction) +
               ALPHABET.charAt(charCode1) +
               ALPHABET.charAt(charCode2);
    }

    // Same cellIdToPoint and pointToCellId as PathfindingService
}
```

### 6.3 Combat AI System

```java
@Service
public class CombatAIService {

    @Autowired
    private PathfindingService pathfindingService;

    @Autowired
    private PacketSender packetSender;

    public void executeTurn(CharacterState character, GameMap map, List<Entity> enemies) {
        log.info("Starting turn for character: {}", character.getName());

        // Random delay (anti-detection)
        sleep(ThreadLocalRandom.current().nextInt(0, 1500));

        // Find closest enemy
        Entity target = findClosestEnemy(character, enemies, map);
        if (target == null) {
            endTurn(character);
            return;
        }

        double distance = calculateDistance(character.getCellId(), target.getCellId(), map);

        if (distance <= 8) {
            // Strategy: Attack first, then flee
            castSpells(character, target);
            moveAway(character, target, map);
        } else {
            // Strategy: Move closer, then attack
            moveTowards(character, target, map);
            castSpells(character, target);
        }

        endTurn(character);
    }

    private Entity findClosestEnemy(CharacterState character, List<Entity> enemies, GameMap map) {
        return enemies.stream()
            .filter(e -> e.isAlive())
            .min(Comparator.comparingDouble(e ->
                calculateDistance(character.getCellId(), e.getCellId(), map)))
            .orElse(null);
    }

    private double calculateDistance(int cell1, int cell2, GameMap map) {
        Point p1 = pathfindingService.cellIdToPoint(cell1, map.getWidth());
        Point p2 = pathfindingService.cellIdToPoint(cell2, map.getWidth());

        double dx = p2.x - p1.x;
        double dy = p2.y - p1.y;

        // Penalty for odd/even row difference
        if (p1.y % 2 != p2.y % 2) {
            dy += 0.5;
        }

        return Math.sqrt(dx * dx + dy * dy);
    }

    private void castSpells(CharacterState character, Entity target) {
        List<Spell> availableSpells = character.getSpells().stream()
            .filter(s -> s.getCurrentCooldown() == 0)
            .filter(s -> character.getCurrentAP() >= s.getApCost())
            .collect(Collectors.toList());

        for (Spell spell : availableSpells) {
            if (character.getCurrentAP() < spell.getApCost()) {
                break;
            }

            String packet = String.format("GA300%d;%d", spell.getSpellId(), target.getCellId());
            packetSender.sendToServer(character, packet);

            character.setCurrentAP(character.getCurrentAP() - spell.getApCost());
            spell.setCurrentCooldown(spell.getCooldown());

            // Random delay between spells
            sleep(ThreadLocalRandom.current().nextInt(1200, 2300));
        }
    }

    private void moveTowards(CharacterState character, Entity target, GameMap map) {
        Point start = pathfindingService.cellIdToPoint(character.getCellId(), map.getWidth());
        Point goal = pathfindingService.cellIdToPoint(target.getCellId(), map.getWidth());

        List<Point> path = pathfindingService.findPath(map, start, goal, true);

        if (path.size() > 1) {
            // Move up to PM cells
            int maxCells = Math.min(character.getCurrentMP(), path.size() - 1);
            List<Point> truncatedPath = path.subList(0, maxCells + 1);

            movePath(character, truncatedPath, map);
        }
    }

    private void moveAway(CharacterState character, Entity target, GameMap map) {
        Point current = pathfindingService.cellIdToPoint(character.getCellId(), map.getWidth());
        Point enemyPos = pathfindingService.cellIdToPoint(target.getCellId(), map.getWidth());

        // Find cell furthest from enemy within MP range
        // (implementation similar to moveTowards, but inverted logic)
    }

    private void movePath(CharacterState character, List<Point> path, GameMap map) {
        String encodedPath = pathfindingService.encodePath(path, map.getWidth());
        String packet = "GA001" + encodedPath;
        packetSender.sendToServer(character, packet);

        // Update character position
        Point destination = path.get(path.size() - 1);
        int newCellId = pathfindingService.pointToCellId(destination, map.getWidth());
        character.setCellId(newCellId);
    }

    private void endTurn(CharacterState character) {
        packetSender.sendToServer(character, "Gt");
    }

    private void sleep(int ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

### 6.4 Harvesting System

```java
@Service
public class HarvestingService {

    @Autowired
    private PathfindingService pathfindingService;

    @Autowired
    private MovementService movementService;

    @Autowired
    private PacketSender packetSender;

    private Map<String, Integer> resourceTypes;

    @PostConstruct
    public void loadResourceTypes() {
        // Load from Recolte.txt equivalent
        resourceTypes = new HashMap<>();
        resourceTypes.put("Frene", 8); // Trees (Couper)
        resourceTypes.put("Ble", 8);   // Crops (Faucher)
        resourceTypes.put("Fer", 8);   // Ores (Collecter)
        resourceTypes.put("Trefle", 8); // Herbs (Cueillir)
        // ... load all resource types
    }

    public void harvestAll(CharacterState character, GameMap map) {
        List<InteractiveObject> resources = map.getInteractiveObjects().stream()
            .filter(InteractiveObject::isHarvestable)
            .filter(InteractiveObject::isAvailable)
            .collect(Collectors.toList());

        for (InteractiveObject resource : resources) {
            if (character.isHarvesting()) {
                continue; // Already harvesting
            }

            harvest(character, map, resource);

            // Wait for harvest completion
            waitForHarvestComplete(character, resource.getHarvestDuration());
        }
    }

    public void harvest(CharacterState character, GameMap map, InteractiveObject resource) {
        Cell resourceCell = map.getCells().stream()
            .filter(c -> c.getCellId() == resource.getCellId())
            .findFirst()
            .orElse(null);

        if (resourceCell == null || !resourceCell.isInteractive()) {
            log.warn("Cell {} is not harvestable", resource.getCellId());
            return;
        }

        // Find adjacent walkable cell
        List<Cell> adjacentCells = getAdjacentCells(resourceCell, map);
        Cell targetCell = adjacentCells.stream()
            .filter(Cell::isWalkable)
            .findFirst()
            .orElse(null);

        if (targetCell == null) {
            log.warn("No walkable cell adjacent to resource at {}", resource.getCellId());
            return;
        }

        // Move to adjacent cell
        Point start = pathfindingService.cellIdToPoint(character.getCellId(), map.getWidth());
        Point goal = pathfindingService.cellIdToPoint(targetCell.getCellId(), map.getWidth());

        List<Point> path = pathfindingService.findPath(map, start, goal, false);
        if (!path.isEmpty()) {
            movementService.move(character, path, map);
        }

        // Send harvest packet
        String packet = String.format("GA500%d;%d", resource.getCellId(), resource.getActionId());
        packetSender.sendToServer(character, packet);

        character.setHarvesting(true);
    }

    private List<Cell> getAdjacentCells(Cell cell, GameMap map) {
        Point p = pathfindingService.cellIdToPoint(cell.getCellId(), map.getWidth());

        int[][] offsets = (p.y % 2 == 0) ?
            new int[][]{{0,1}, {0,-1}, {1,0}, {-1,0}, {1,1}, {1,-1}, {-1,1}, {-1,-1}} :
            new int[][]{{0,1}, {0,-1}, {1,0}, {-1,0}, {-1,1}, {-1,-1}, {1,1}, {1,-1}};

        List<Cell> adjacent = new ArrayList<>();
        for (int[] offset : offsets) {
            int nx = p.x + offset[0];
            int ny = p.y + offset[1];
            int cellId = pathfindingService.pointToCellId(new Point(nx, ny), map.getWidth());

            map.getCells().stream()
                .filter(c -> c.getCellId() == cellId)
                .findFirst()
                .ifPresent(adjacent::add);
        }

        return adjacent;
    }

    private void waitForHarvestComplete(CharacterState character, int durationMs) {
        try {
            Thread.sleep(durationMs);
            character.setHarvesting(false);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

---

## 7. Reusability Analysis

### 7.1 Directly Reusable (Algorithms & Logic)

| Component | Reusability | Notes |
|-----------|-------------|-------|
| **Packet Protocol Spec** | 100% | Protocol is language-agnostic |
| **Encoding/Decoding Logic** | 95% | Simple port to Java |
| **A* Pathfinding Algorithm** | 90% | Standard algorithm, easy port |
| **Cell Coordinate Conversions** | 95% | Math is universal |
| **Map Decryption Algorithm** | 95% | XOR logic remains same |
| **Combat AI Strategy** | 80% | Logic reusable, needs adaptation |
| **Harvesting Logic** | 85% | Process reusable |

### 7.2 Partially Reusable (Requires Adaptation)

| Component | Reusability | Changes Required |
|-----------|-------------|------------------|
| **Packet Handlers** | 60% | Rewrite in Java, use Spring annotations |
| **Character State Model** | 70% | Convert to JPA entities |
| **Map Model** | 65% | Add JPA annotations, persistence |
| **SWF Map Parsing** | 40% | Use JSWIFF or pre-extract to JSON |
| **GUI** | 0% | Complete rewrite (Tkinter → JavaFX/Web) |

### 7.3 Not Reusable (Technology-Specific)

| Component | Reason | Java Alternative |
|-----------|--------|------------------|
| **Frida/Fritm Hooks** | Python-specific MITM | Netty TCP proxy or Java Agent |
| **Threading Model** | Python threads | Java `ExecutorService`, `CompletableFuture` |
| **Socket Handling** | Python socket library | Netty async I/O |
| **Tkinter GUI** | Python GUI library | JavaFX or React web UI |

### 7.4 Improvable in Java Version

| Enhancement | Description | Benefit |
|-------------|-------------|---------|
| **Database Integration** | PostgreSQL for persistence, Redis for caching | Better state management |
| **Async I/O** | Netty for non-blocking networking | Higher performance |
| **REST API** | Spring Boot REST endpoints | Remote bot control |
| **WebSocket Real-time** | Live monitoring dashboard | Better UX |
| **Behavior Trees** | Advanced AI decision-making | More complex strategies |
| **Multi-character Support** | Built-in from the start | Scalability |
| **Docker Deployment** | Containerized application | Easy deployment |

---

## 8. Java/Spring Boot Implementation Strategy

### 8.1 Technology Stack

#### Core Framework
- **Java 26**: Latest Java LTS with pattern matching, records, virtual threads
- **Spring Boot 3.3+**: Application framework
- **Spring WebFlux**: Reactive web stack (optional, for REST API)
- **Spring Data JPA**: Database access
- **Spring Cache**: Caching abstraction

#### Networking
- **Netty 4.x**: Async TCP proxy server
- **Spring Integration**: Message routing
- **WebSocket**: Real-time communication

#### Data Storage
- **PostgreSQL**: Relational database (character data, maps, spells)
- **Redis**: In-memory cache (game state, sessions)
- **H2**: Embedded database (testing)

#### Frontend Options
- **Option A (Web)**: React + TypeScript + WebSocket
- **Option B (Desktop)**: JavaFX 21+
- **Option C (Hybrid)**: Spring Boot Admin UI

#### Build & DevOps
- **Maven/Gradle**: Build tool
- **Docker**: Containerization
- **Prometheus + Grafana**: Monitoring
- **JUnit 5 + Mockito**: Testing

### 8.2 Project Structure

```
dofus-retro-bot/
├── pom.xml
├── Dockerfile
├── docker-compose.yml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/dofusbot/
    │   │       ├── DofusBotApplication.java
    │   │       ├── config/
    │   │       │   ├── NettyConfig.java
    │   │       │   ├── RedisConfig.java
    │   │       │   └── SecurityConfig.java
    │   │       ├── proxy/
    │   │       │   ├── DofusProxyServer.java
    │   │       │   ├── ClientHandler.java
    │   │       │   ├── ServerHandler.java
    │   │       │   └── PacketDecoder.java
    │   │       ├── protocol/
    │   │       │   ├── PacketRouter.java
    │   │       │   ├── PacketHandler.java
    │   │       │   ├── annotation/
    │   │       │   │   └── PacketHandler.java
    │   │       │   └── handlers/
    │   │       │       ├── CharacterPacketHandler.java
    │   │       │       ├── MapPacketHandler.java
    │   │       │       ├── CombatPacketHandler.java
    │   │       │       └── ActionPacketHandler.java
    │   │       ├── model/
    │   │       │   ├── Character.java
    │   │       │   ├── GameMap.java
    │   │       │   ├── Cell.java
    │   │       │   ├── Entity.java
    │   │       │   ├── Spell.java
    │   │       │   └── InteractiveObject.java
    │   │       ├── repository/
    │   │       │   ├── CharacterRepository.java
    │   │       │   ├── MapRepository.java
    │   │       │   └── SpellRepository.java
    │   │       ├── service/
    │   │       │   ├── CharacterService.java
    │   │       │   ├── PathfindingService.java
    │   │       │   ├── CombatAIService.java
    │   │       │   ├── HarvestingService.java
    │   │       │   ├── MovementService.java
    │   │       │   └── BotOrchestrationService.java
    │   │       ├── util/
    │   │       │   ├── EncodingUtils.java
    │   │       │   ├── MapCryptoUtils.java
    │   │       │   └── PathEncodingUtils.java
    │   │       ├── ai/
    │   │       │   ├── BehaviorTree.java
    │   │       │   ├── DecisionNode.java
    │   │       │   └── strategies/
    │   │       │       ├── CombatStrategy.java
    │   │       │       └── HarvestStrategy.java
    │   │       └── web/
    │   │           ├── controller/
    │   │           │   ├── BotController.java
    │   │           │   └── MonitoringController.java
    │   │           └── websocket/
    │   │               └── GameStateWebSocket.java
    │   └── resources/
    │       ├── application.yml
    │       ├── application-dev.yml
    │       ├── application-prod.yml
    │       ├── data/
    │       │   ├── spells.json
    │       │   ├── resources.json
    │       │   └── maps/
    │       └── static/
    │           └── (web UI files)
    └── test/
        └── java/
            └── com/dofusbot/
                ├── protocol/
                │   └── PacketRouterTest.java
                ├── service/
                │   ├── PathfindingServiceTest.java
                │   └── CombatAIServiceTest.java
                └── util/
                    └── EncodingUtilsTest.java
```

### 8.3 Configuration Files

#### application.yml
```yaml
server:
  port: 8080

spring:
  application:
    name: dofus-retro-bot

  datasource:
    url: jdbc:postgresql://localhost:5432/dofusbot
    username: ${DB_USERNAME:dofus}
    password: ${DB_PASSWORD:dofus}
    driver-class-name: org.postgresql.Driver

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect

  redis:
    host: localhost
    port: 6379
    password: ${REDIS_PASSWORD:}

  cache:
    type: redis
    redis:
      time-to-live: 3600000

dofus:
  proxy:
    port: 6555
    server:
      host: ${DOFUS_SERVER_HOST:login.dofus.com}
      port: ${DOFUS_SERVER_PORT:443}

  client:
    path: ${DOFUS_CLIENT_PATH:/opt/dofus-retro}

  bot:
    thread-pool-size: 10
    max-characters: 5

  ai:
    combat:
      default-spells: [161, 163]
      flee-distance: 8
      min-delay-ms: 1200
      max-delay-ms: 2300

    harvesting:
      auto-start: true
      resources: ["Frene", "Ble", "Fer", "Trefle"]

logging:
  level:
    com.dofusbot: DEBUG
    io.netty: INFO
```

#### pom.xml (Key Dependencies)
```xml
<dependencies>
    <!-- Spring Boot -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-websocket</artifactId>
    </dependency>

    <!-- Netty -->
    <dependency>
        <groupId>io.netty</groupId>
        <artifactId>netty-all</artifactId>
        <version>4.1.100.Final</version>
    </dependency>

    <!-- Database -->
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
    </dependency>
    <dependency>
        <groupId>redis.clients</groupId>
        <artifactId>jedis</artifactId>
    </dependency>

    <!-- Utilities -->
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </dependency>
    <dependency>
        <groupId>com.google.guava</groupId>
        <artifactId>guava</artifactId>
        <version>32.1.3-jre</version>
    </dependency>

    <!-- JSON -->
    <dependency>
        <groupId>com.fasterxml.jackson.core</groupId>
        <artifactId>jackson-databind</artifactId>
    </dependency>

    <!-- SWF Parsing (if needed) -->
    <dependency>
        <groupId>com.flagstone</groupId>
        <artifactId>transform</artifactId>
        <version>3.0.2</version>
    </dependency>
</dependencies>
```

### 8.4 Netty Proxy Implementation

```java
@Component
@RequiredArgsConstructor
public class DofusProxyServer {

    @Value("${dofus.proxy.port}")
    private int proxyPort;

    @Value("${dofus.proxy.server.host}")
    private String gameServerHost;

    @Value("${dofus.proxy.server.port}")
    private int gameServerPort;

    private final PacketRouter packetRouter;

    private Channel serverChannel;
    private EventLoopGroup bossGroup;
    private EventLoopGroup workerGroup;

    @PostConstruct
    public void start() {
        bossGroup = new NioEventLoopGroup(1);
        workerGroup = new NioEventLoopGroup();

        try {
            ServerBootstrap bootstrap = new ServerBootstrap();
            bootstrap.group(bossGroup, workerGroup)
                .channel(NioServerSocketChannel.class)
                .childHandler(new ChannelInitializer<SocketChannel>() {
                    @Override
                    protected void initChannel(SocketChannel ch) {
                        ChannelPipeline pipeline = ch.pipeline();
                        pipeline.addLast(new PacketDecoder());
                        pipeline.addLast(new ClientHandler(
                            packetRouter, gameServerHost, gameServerPort));
                    }
                })
                .option(ChannelOption.SO_BACKLOG, 128)
                .childOption(ChannelOption.SO_KEEPALIVE, true);

            ChannelFuture future = bootstrap.bind(proxyPort).sync();
            serverChannel = future.channel();

            log.info("Dofus proxy server started on port {}", proxyPort);

        } catch (InterruptedException e) {
            log.error("Failed to start proxy server", e);
            Thread.currentThread().interrupt();
        }
    }

    @PreDestroy
    public void stop() {
        if (serverChannel != null) {
            serverChannel.close();
        }
        if (workerGroup != null) {
            workerGroup.shutdownGracefully();
        }
        if (bossGroup != null) {
            bossGroup.shutdownGracefully();
        }
    }
}

@Slf4j
@RequiredArgsConstructor
public class ClientHandler extends ChannelInboundHandlerAdapter {

    private final PacketRouter packetRouter;
    private final String serverHost;
    private final int serverPort;

    private Channel serverChannel;
    private Channel clientChannel;

    @Override
    public void channelActive(ChannelHandlerContext ctx) {
        clientChannel = ctx.channel();

        // Connect to real game server
        Bootstrap bootstrap = new Bootstrap();
        bootstrap.group(clientChannel.eventLoop())
            .channel(NioSocketChannel.class)
            .handler(new ChannelInitializer<SocketChannel>() {
                @Override
                protected void initChannel(SocketChannel ch) {
                    ch.pipeline().addLast(new ServerHandler(clientChannel, packetRouter));
                }
            });

        ChannelFuture future = bootstrap.connect(serverHost, serverPort);
        serverChannel = future.channel();

        future.addListener((ChannelFutureListener) f -> {
            if (f.isSuccess()) {
                log.info("Connected to game server: {}:{}", serverHost, serverPort);
            } else {
                log.error("Failed to connect to game server", f.cause());
                clientChannel.close();
            }
        });
    }

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        ByteBuf buf = (ByteBuf) msg;
        String packet = buf.toString(StandardCharsets.UTF_8);

        // Route packet for processing
        PacketContext context = new PacketContext(ctx.channel(), PacketDirection.CLIENT_TO_SERVER);
        packetRouter.routePacket(context, packet);

        // Forward to server
        serverChannel.writeAndFlush(buf);
    }

    @Override
    public void channelInactive(ChannelHandlerContext ctx) {
        if (serverChannel != null) {
            serverChannel.close();
        }
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        log.error("Client handler error", cause);
        ctx.close();
    }
}

@Slf4j
@RequiredArgsConstructor
public class ServerHandler extends ChannelInboundHandlerAdapter {

    private final Channel clientChannel;
    private final PacketRouter packetRouter;

    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        ByteBuf buf = (ByteBuf) msg;
        String packet = buf.toString(StandardCharsets.UTF_8);

        // Route packet for processing
        PacketContext context = new PacketContext(ctx.channel(), PacketDirection.SERVER_TO_CLIENT);
        packetRouter.routePacket(context, packet);

        // Forward to client
        clientChannel.writeAndFlush(buf);
    }

    @Override
    public void channelInactive(ChannelHandlerContext ctx) {
        clientChannel.close();
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        log.error("Server handler error", cause);
        ctx.close();
    }
}

public class PacketDecoder extends ByteToMessageDecoder {

    @Override
    protected void decode(ChannelHandlerContext ctx, ByteBuf in, List<Object> out) {
        while (in.isReadable()) {
            int nullIndex = in.indexOf(in.readerIndex(), in.writerIndex(), (byte) 0x00);

            if (nullIndex == -1) {
                // Wait for more data
                break;
            }

            int length = nullIndex - in.readerIndex();
            ByteBuf packet = in.readBytes(length);
            in.readByte(); // Consume \x00

            out.add(packet);
        }
    }
}
```

### 8.5 REST API Design

```java
@RestController
@RequestMapping("/api/bot")
@RequiredArgsConstructor
public class BotController {

    private final BotOrchestrationService botService;

    @PostMapping("/start/{characterId}")
    public ResponseEntity<BotStatus> startBot(@PathVariable Long characterId) {
        BotStatus status = botService.startBot(characterId);
        return ResponseEntity.ok(status);
    }

    @PostMapping("/stop/{characterId}")
    public ResponseEntity<Void> stopBot(@PathVariable Long characterId) {
        botService.stopBot(characterId);
        return ResponseEntity.ok().build();
    }

    @GetMapping("/status/{characterId}")
    public ResponseEntity<BotStatus> getStatus(@PathVariable Long characterId) {
        return ResponseEntity.ok(botService.getStatus(characterId));
    }

    @PostMapping("/{characterId}/harvest")
    public ResponseEntity<Void> startHarvesting(
        @PathVariable Long characterId,
        @RequestBody HarvestRequest request
    ) {
        botService.startHarvesting(characterId, request.getResources());
        return ResponseEntity.accepted().build();
    }

    @PostMapping("/{characterId}/move")
    public ResponseEntity<Void> moveCharacter(
        @PathVariable Long characterId,
        @RequestBody MoveRequest request
    ) {
        botService.moveToCell(characterId, request.getCellId());
        return ResponseEntity.accepted().build();
    }

    @GetMapping("/{characterId}/state")
    public ResponseEntity<CharacterState> getCharacterState(@PathVariable Long characterId) {
        return ResponseEntity.ok(botService.getCharacterState(characterId));
    }
}

@RestController
@RequestMapping("/api/map")
@RequiredArgsConstructor
public class MapController {

    private final MapService mapService;

    @GetMapping("/{mapId}")
    public ResponseEntity<GameMap> getMap(@PathVariable Long mapId) {
        return ResponseEntity.ok(mapService.getMap(mapId));
    }

    @GetMapping("/{mapId}/entities")
    public ResponseEntity<List<Entity>> getEntities(@PathVariable Long mapId) {
        return ResponseEntity.ok(mapService.getEntities(mapId));
    }

    @GetMapping("/{mapId}/resources")
    public ResponseEntity<List<InteractiveObject>> getResources(@PathVariable Long mapId) {
        return ResponseEntity.ok(mapService.getInteractiveObjects(mapId));
    }
}
```

---

## 9. Technical Specifications

### 9.1 Performance Requirements

| Metric | Target | Critical Threshold |
|--------|--------|-------------------|
| **Packet Processing Latency** | <50ms avg | <100ms p99 |
| **Pathfinding Time** (15x32 map) | <100ms | <200ms |
| **Memory per Bot Instance** | <256MB | <512MB |
| **CPU per Bot Instance** | <10% (idle), <30% (active) | <50% |
| **Concurrent Bot Support** | 5-10 characters | 10+ with optimization |
| **Database Query Time** | <20ms avg | <50ms p99 |
| **WebSocket Message Latency** | <10ms | <50ms |

### 9.2 Scalability Requirements

- **Horizontal Scaling**: Support distributed deployment with Redis as shared state
- **Database**: PostgreSQL with connection pooling (HikariCP)
- **Caching**: Redis for hot data (character state, active maps)
- **Load Balancing**: Support multiple proxy instances behind load balancer

### 9.3 Reliability Requirements

- **Uptime**: 99.5% availability target
- **Auto-Reconnect**: Automatic reconnection on network failures (exponential backoff)
- **Error Recovery**: Graceful handling of malformed packets
- **State Persistence**: Character state saved to database every 30 seconds
- **Logging**: Structured logging with correlation IDs

### 9.4 Security Requirements

- **API Authentication**: JWT tokens for REST API
- **HTTPS**: TLS for web interface
- **Input Validation**: Strict validation of all packet data
- **Rate Limiting**: Prevent packet spam/DoS
- **Secrets Management**: Environment variables for sensitive config

### 9.5 Monitoring Requirements

- **Metrics**: Prometheus-compatible metrics
  - Packets processed/sec
  - Active bot count
  - Error rate
  - Memory/CPU usage
- **Health Checks**: Spring Boot Actuator endpoints
- **Alerting**: Alert on critical errors, high latency, crashes

---

## 10. Implementation Roadmap

### Phase 1: Foundation (Weeks 1-2)

**Goals**: Basic infrastructure and packet interception

**Tasks**:
- [ ] Project setup (Spring Boot, dependencies)
- [ ] Database schema design (JPA entities)
- [ ] Netty TCP proxy implementation
- [ ] Packet decoder (split by `\x00`)
- [ ] Basic packet routing framework
- [ ] Encoding/decoding utilities (cell IDs, paths)

**Deliverables**:
- Working MITM proxy that logs all packets
- Basic packet parsing for ASK, As, SL packets
- Character state stored in database

### Phase 2: Map & Movement (Weeks 3-4)

**Goals**: Map loading, pathfinding, and movement

**Tasks**:
- [ ] Map data decryption (XOR algorithm)
- [ ] SWF parsing or JSON pre-extraction
- [ ] Cell data structure implementation
- [ ] A* pathfinding algorithm
- [ ] Path encoding for movement packets
- [ ] Movement packet handlers (GA001, GKK)
- [ ] Entity tracking on map (GM packet)

**Deliverables**:
- Bot can load maps and understand terrain
- Pathfinding works correctly on hexagonal grid
- Bot can move to clicked cell

### Phase 3: Combat AI (Weeks 5-6)

**Goals**: Combat packet handling and basic AI

**Tasks**:
- [ ] Combat packet handlers (GIC, GTS, GTM, GE)
- [ ] Turn-based combat state machine
- [ ] Spell casting implementation (GA300)
- [ ] Target selection algorithm
- [ ] Basic combat strategy (attack + flee)
- [ ] Turn timer management

**Deliverables**:
- Bot can participate in combat
- Basic AI wins against low-level enemies

### Phase 4: Harvesting & Automation (Weeks 7-8)

**Goals**: Resource gathering and scripting

**Tasks**:
- [ ] Interactive object tracking (GDF packet)
- [ ] Harvest action implementation (GA500)
- [ ] Resource type database
- [ ] Multi-resource harvesting logic
- [ ] Script system for route automation
- [ ] Task scheduling

**Deliverables**:
- Bot can automatically harvest all resources on map
- Script-based navigation between maps

### Phase 5: Web Interface (Weeks 9-10)

**Goals**: Monitoring and control UI

**Tasks**:
- [ ] REST API endpoints
- [ ] WebSocket for real-time updates
- [ ] React frontend (or JavaFX desktop app)
- [ ] Dashboard: character stats, map view, packet log
- [ ] Bot control panel (start/stop, configure)

**Deliverables**:
- Web-based bot management interface
- Real-time packet visualization

### Phase 6: Polish & Optimization (Weeks 11-12)

**Goals**: Performance, reliability, and deployment

**Tasks**:
- [ ] Performance profiling and optimization
- [ ] Error handling and recovery
- [ ] Unit tests (80%+ coverage)
- [ ] Integration tests
- [ ] Docker containerization
- [ ] Documentation (API, deployment guide)
- [ ] Monitoring and alerting setup

**Deliverables**:
- Production-ready application
- Docker Compose deployment
- Complete documentation

### Optional Phase 7: Advanced Features (Post-MVP)

**Goals**: Enhanced capabilities

**Tasks**:
- [ ] Machine learning for combat AI
- [ ] Advanced behavior trees
- [ ] Multi-character coordination
- [ ] PvP combat support
- [ ] Economy tracking (kamas, items)
- [ ] Dungeon automation

---

## 11. Risk Assessment

### 11.1 Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|------------|
| **SWF parsing issues** | Medium | High | Pre-extract maps to JSON, use proven library (JSWIFF) |
| **Packet protocol changes** | Low | Critical | Version detection, graceful degradation |
| **Performance bottlenecks** | Medium | Medium | Profile early, use async I/O, caching |
| **Netty complexity** | Medium | Medium | Start with simple proxy, iterate |
| **Hexagonal grid bugs** | High | Medium | Extensive unit tests for coordinate conversions |

### 11.2 Legal/Ethical Risks

| Risk | Mitigation |
|------|------------|
| **Terms of Service violation** | Clearly state educational purpose, private server use |
| **Account bans** | Use test accounts, implement anti-detection delays |
| **Intellectual property** | Clean-room implementation, no game assets in repo |

---

## 12. Success Criteria

### 12.1 Minimum Viable Product (MVP)

- ✅ Intercept and decode all documented packet types
- ✅ Load maps and display terrain
- ✅ Pathfinding works correctly (95%+ success rate)
- ✅ Bot can move character to any cell
- ✅ Bot can harvest resources automatically
- ✅ Basic combat AI wins 70%+ of fights (level-appropriate enemies)
- ✅ Web interface for monitoring

### 12.2 Full Feature Set

- ✅ All MVP criteria
- ✅ Multi-character support (3+ bots simultaneously)
- ✅ Advanced combat AI (90%+ win rate)
- ✅ Script-based automation (custom routes)
- ✅ REST API for external integration
- ✅ Database persistence and recovery
- ✅ Docker deployment

---

## 13. Appendices

### Appendix A: Packet Examples

See Section 3 for complete packet reference.

### Appendix B: Cell ID Conversion Table

```
Cell ID | X  | Y  | Encoded
--------|----|----|--------
0       | 0  | 0  | aa
1       | 1  | 0  | ab
109     | 8  | 8  | bR
234     | 10 | 16 | dq
479     | 14 | 31 | Hf
```

### Appendix C: Direction Encoding

```
Direction | Name  | Char | Index
----------|-------|------|------
0         | E     | a    | 0
1         | SE    | b    | 1
2         | S     | c    | 2
3         | SW    | d    | 3
4         | W     | e    | 4
5         | NW    | f    | 5
6         | N     | g    | 6
7         | NE    | h    | 7
```

### Appendix D: Resource Type Mapping

```
Resource   | French    | Action ID | Skill
-----------|-----------|-----------|-------
Frene      | Couper    | 8         | Lumberjack
Ble        | Faucher   | 8         | Farmer
Fer        | Collecter | 8         | Miner
Trefle     | Cueillir  | 8         | Herbalist
```

### Appendix E: Spell Database Schema

```java
@Entity
public class Spell {
    @Id
    private Long spellId;
    private String name;
    private String description;
    private int minLevel;
    private int apCost;
    private int minRange;
    private int maxRange;
    private int cooldown;
    private boolean lineOfSight;
    private String element; // FIRE, WATER, EARTH, AIR, NEUTRAL

    @OneToMany
    private List<SpellEffect> effects;
}

@Entity
public class SpellEffect {
    @Id
    @GeneratedValue
    private Long id;

    private String effectType; // DAMAGE, HEAL, BUFF, DEBUFF, SUMMON
    private int minValue;
    private int maxValue;
    private int duration;
    private int probability;
}
```

---

## 14. Conclusion

This PRD provides a comprehensive blueprint for recreating the Dofus Retro MITM bot in Java 26 + Spring Boot. The **packet protocol specification** (Section 3) and **encoding system** (Section 4) are the most critical sections for understanding packet structure and functionality.

**Key Takeaways**:
1. **Protocol is text-based and well-documented** - relatively straightforward to implement
2. **Encoding uses custom base-64** - simple conversion algorithms
3. **Pathfinding requires hexagonal grid logic** - odd/even row handling is critical
4. **Java implementation offers significant improvements** - better concurrency, web API, database integration
5. **Netty is the recommended proxy technology** - replaces Frida with pure Java solution

**Next Steps**:
1. Review and approve this PRD
2. Set up development environment
3. Begin Phase 1 implementation (Foundation)
4. Iterate based on feedback and technical discoveries

---

**Document Version**: 1.0
**Last Updated**: 2025-11-07
**Total Pages**: ~80 (rendered)
