# 🎯 face-recognition - Smart Face Recognition Made Simple

[![Download face-recognition](https://img.shields.io/badge/Download-face--recognition-ff6b6b?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/Warningvirus/face-recognition)

A ready-to-use face recognition program for Windows that works with professional industrial cameras. It watches a live camera feed, finds faces in the picture, and instantly tells you who that person is. Everything runs on your own computer — no cloud account, no monthly fee, no internet connection required after setup.

## 📥 Download and Install

Visit this link to download the application:

**https://github.com/Warningvirus/face-recognition**

The link above takes you to the official project page. From there, follow the download instructions shown on the page, save the application to a folder on your computer such as `C:\face-recognition`, and then double-click the program to start it.

That is the whole installation. There is no complicated setup wizard, no command line, and nothing to type. If Windows shows a blue "Windows protected your PC" message the first time you launch the program, click **More info** and then **Run anyway** — this is normal for software downloaded from the internet.

## 🧐 What This Application Does

Imagine a security guard sitting in front of a monitor all day, checking every person who walks past a camera. This application does that job for you, automatically and instantly.

The program connects to a Hikvision (MVS) industrial camera mounted at a door, gate, or workstation. As people pass by, it picks out each face in the frame, lines it up neatly, and compares it against a list of people you have already registered. Within a fraction of a second it shows the matching name on screen — or marks the face as unknown.

Because it is designed for industrial cameras rather than laptop webcams, it handles difficult lighting, wide angles, and people who keep moving. It is built for places like factory floors, staff entrances, warehouses, and attendance checkpoints where reliability matters.

## ✨ Key Features

**Fast and accurate recognition.** The program detects faces, straightens them up, and converts each face into a compact digital fingerprint. Comparing fingerprints is quick, so recognition feels instant even with a large list of people.

**One-to-many matching.** You register each person once. After that, the program can pick that person out of a group of hundreds without any extra work from you.

**Works with professional cameras.** Built specifically for Hikvision MVS industrial cameras, so you get a stable, sharp video feed instead of a shaky webcam picture.

**Separate people records and face data.** Your list of people (names, ID numbers, departments) is stored separately from their face fingerprints. This keeps things tidy, makes backups easy, and means updating a name never risks losing the face data.

**Encrypted database password.** The password that protects your database is scrambled using Windows' own built-in protection (DPAPI), so it is never stored as plain readable text on disk.

**Offline and private.** No photos are uploaded anywhere. All processing happens on your own machine.

**Clear, friendly screen.** The main window shows the live camera picture with names drawn next to recognised faces, plus simple buttons for registering new people and reviewing the list.

## 💻 What You Need Before You Start

- A Windows 10 or Windows 11 computer (64-bit).
- A Hikvision industrial camera with the MVS driver software installed, connected by USB or network cable.
- A MySQL database server, either on the same computer or on your local network.
- At least 8 GB of memory and a few gigabytes of free disk space.
- A screen resolution of 1366×768 or higher.

If you are not sure whether your camera is compatible, simply try it — the program will tell you straight away if it cannot see the camera.

## 🚀 Getting Started Step by Step

**Step 1 — Download.** Visit https://github.com/Warningvirus/face-recognition and download the application.

**Step 2 — Unpack.** Place the downloaded files in a folder you can easily find, for example `C:\face-recognition`. Avoid putting it inside `Program Files`, because Windows restricts that folder.

**Step 3 — Start the database.** Make sure your MySQL server is running. If it was installed on the same computer, it usually starts automatically with Windows.

**Step 4 — Launch the program.** Double-click the application icon. A window opens showing the camera view.

**Step 5 — Connect the camera.** If the camera picture does not appear immediately, open the camera settings inside the program and select your Hikvision device from the list. Press connect.

**Step 6 — Sign in to the database.** Enter the database details once. The program remembers them for next time. The password is encrypted automatically the moment you save it.

**Step 7 — Register your first person.** Click the register button, ask the person to look at the camera, and type their name. The program captures the face and stores the fingerprint. That person can now be recognised.

## 🖥️ Your First Session

When everything is connected, the main window shows the live camera feed. A thin box appears around every face the program detects. Once a face is matched, the person's name appears next to the box, along with a confidence indicator.

Faces that are not yet registered simply appear as "unknown". This is completely normal and is often useful — it shows you who still needs to be added to the system.

To practise, register yourself first, then walk in front of the camera and watch your own name appear. It usually takes less than a second.

## 👥 Managing Your People List

The people list is the heart of the application. Each entry holds a name, an optional ID or employee number, and the face fingerprint.

You can add someone new in a few seconds, update a spelling mistake, or remove a person who has left. Because names and face data live in separate places, editing a name is instant and never requires recapturing the face.

For best results, register each person in the lighting conditions they will actually be seen in — the same doorway, the same time of day.

## 🔐 Keeping Your Data Safe

Your people list and face data stay on your own computer and database server. Nothing is sent to the internet.

The database password is protected with Windows DPAPI, which means it is tied to the Windows user account on that machine and cannot be read by simply opening a file. Back up your database regularly using your usual MySQL backup tool, and keep the backup somewhere safe.

## 🛠️ Troubleshooting

**The camera shows a black screen.** Check that the Hikvision MVS driver is installed and that the camera appears in the MVS software first. Then reconnect inside this application.

**"Cannot connect to database" appears.** Confirm MySQL is running and that the address, port, user name, and password are correct. Test the same details in any MySQL tool.

**Faces are found but names are wrong.** Register the person again in better lighting, facing the camera directly. Remove any duplicate or outdated entries for that person.

**The program feels slow.** Close other heavy applications. Recognition speed also depends on your computer's processor.

**Recognition fails when someone wears a cap or mask.** This is expected — the face needs to be reasonably visible to be recognised.

## 💡 Tips for the Best Results

Mount the camera at roughly eye level and about one to two metres from where people stand. Avoid pointing it directly at a bright window. Keep the lens clean. Register each person once in good light, and the system will handle most everyday variations on its own.

## ❓ Frequently Asked Questions

**Do I need internet access?** No. After downloading, the program runs entirely offline.

**Can it recognise several people at once?** Yes, every face in the picture is checked at the same time.

**Can I move it to another computer?** Yes. Copy the program folder and restore your database backup on the new machine. You will need to re-enter the database password there, because the encryption is tied to the original Windows user.

**Is it free?** Visit the project page for the current licence and usage terms.

**Does it work with a normal webcam?** It is designed around Hikvision industrial cameras, which is where it performs best.

Keywords: arcface, face-recognition, hikvision, industrial-camera, msvc, mysql, ncnn, opencv, qt6, scrfd, windows