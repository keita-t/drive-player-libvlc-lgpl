The build of libVLC that the DrivePlayer app ships: `com.example.driveplayer.thirdparty:libvlc-lgpl` 3.7.6-50, libVLC 3.0 and its Java bindings (libvlcjni) built from sources under the GNU Lesser General Public License 2.1 or more permissive licenses only, for arm64-v8a. Beside 3.7.6-49's patches, it reports with each time how far the player has read the media ahead of it (`vlc/0138`, `libvlcjni/0008`), which the app shows as its seek bar's buffered range.

Its complete corresponding source is the tag `libvlc-lgpl-3.7.6-50` (branch `main`); see its README. The archive was built by the repository's GitHub Actions (`build.yml`) from the recipe that tag holds.

Maintained documentation: [English](https://github.com/keita-t/drive-player-libvlc-lgpl/blob/main/README.md) / [日本語](https://github.com/keita-t/drive-player-libvlc-lgpl/blob/main/README.ja.md). Patch descriptions: [English](https://github.com/keita-t/drive-player-libvlc-lgpl/blob/libvlc-lgpl-3.7.6-50/PATCHES.md) / [日本語](https://github.com/keita-t/drive-player-libvlc-lgpl/blob/libvlc-lgpl-3.7.6-50/PATCHES.ja.md).

`libvlc-lgpl-3.7.6-50.tar.xz` holds the AAR and its Maven metadata (`repository/com/example/driveplayer/thirdparty/libvlc-lgpl/3.7.6-50/`) and the native output (`versions/3.7.6-50/out/`: the stripped libraries, the Java bindings, each component's license files and `build-info.txt`).

SHA-256: `fb2b4ced2265a5c46e48cfe6d22a090c84b4b9558977ec07b601a3d17834df9f`
