# Music Playlist Manager (Java + MySQL)

A simple **console-based** music playlist management system written in Java. It uses **JDBC** to store songs and playlists in a **MySQL** database.

## What it does

From a menu in the terminal, you can:

- Add songs (title, artist, genre)
- View all songs
- Create playlists
- Add an existing song to a playlist
- View songs inside a playlist

## Tech stack

- Java (JDK 8+ recommended)
- MySQL (tested conceptually with MySQL on `localhost:3306`)
- JDBC driver: MySQL Connector/J

## Prerequisites

- Install a JDK (e.g., Temurin / Oracle JDK) and make sure `java` and `javac` are available in your terminal.
- Verify:

```powershell
java -version
javac -version
```

## Database schema

The database is defined in [db.sql](db.sql):

- `songs(song_id, title, artist, genre)`
- `playlists(playlist_id, name)`
- `playlist_songs(id, playlist_id, song_id)` (join table)

## Setup

### 1) Create the database

Run the SQL script in your MySQL client (MySQL Workbench / CLI):

```sql
SOURCE path/to/db.sql;
```

Or copy/paste the contents of [db.sql](db.sql) into your SQL tool and execute it.

### 2) Configure DB credentials (if needed)

Connection settings are hard-coded in the Java file:

- URL: `jdbc:mysql://localhost:3306/music_db`
- User: `root`
- Password: empty string

If your MySQL username/password are different, edit them in [MusicPlaylistManager.java](MusicPlaylistManager.java).

### 3) Add the MySQL JDBC driver

Download **MySQL Connector/J** (a file like `mysql-connector-j-<version>.jar`) and keep it somewhere on disk.

At runtime, you must include this JAR on the classpath.

## Build and run (Windows / PowerShell)

From the project folder:

```powershell
javac .\MusicPlaylistManager.java
```

Run (replace the JAR path with your actual location):

```powershell
java -cp ".;C:\path\to\mysql-connector-j-<version>.jar" MusicPlaylistManager
```

If you already have a compiled `MusicPlaylistManager.class` in the folder, you can skip `javac` and run the `java -cp ...` command directly.

Notes:
- On Windows, classpath entries are separated by `;`.
- On macOS/Linux, use `:` instead.

## How to use

When the program starts, you’ll see:

1. Add Song
2. View Songs
3. Create Playlist
4. Add Song to Playlist
5. View Playlist
6. Exit

Typical flow:

- Add a few songs (option 1)
- View songs to find `song_id` values (option 2)
- Create a playlist (option 3)
- Add songs to the playlist using IDs (option 4)
- View the playlist contents (option 5)

## Troubleshooting

- **`No suitable driver found`**: the Connector/J JAR is not on the classpath.
- **Connection errors** (e.g. communications link failure): ensure MySQL is running and the URL/port/database match.
- **Access denied**: update `USER` / `PASSWORD` in the Java file.

## Project files

- [MusicPlaylistManager.java](MusicPlaylistManager.java) — main CLI program
- [db.sql](db.sql) — MySQL schema
