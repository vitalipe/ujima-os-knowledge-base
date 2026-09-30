# UjimaOS

This glossary defines the project language used throughout the knowledge base.

## Language

**UjimaOS**:
The project for making shared computers stable, locally manageable, and useful in limited-infrastructure or offline environments.
_Avoid_: Ujima

**Pre-UjimaOS deployment**:
A computer-room installation completed before UjimaOS existed that contributed evidence and design lessons to the project.
_Avoid_: UjimaOS deployment when describing the 2023 or 2024 installations

**UjimaOS deployment**:
A room whose machines run UjimaOS. A room built earlier becomes a UjimaOS deployment only from the day UjimaOS was installed in it.
_Avoid_: using it for the period before that day

## UjimaOS terms

These terms describe UjimaOS as released. They are defined from the public README and changelog of the [code repository](https://github.com/vitalipe/ujima-os), checked against v0.5.2.

**Circle**:
The set of UjimaOS machines on one local network that share one circle key.

**Circle key**:
The shared secret that makes machines one circle. Each site has its own.

**Console**:
The administration surface of UjimaOS. It contains the Circle app, which acts on many machines, and the Setup app, which configures one. It is available only while an admin USB stick is inserted.

**Admin USB stick**:
A USB stick that carries a circle's admin token. Inserting it opens the Console, and removing it closes the Console.

**Focus mode**:
Holding a machine on one application that fills the screen, with switching and closing disabled, until the machine is released.

**Pack**:
The file in which a UjimaOS version is distributed and installed.

**Slot**:
One of the two complete copies of the system on a machine's disk. A machine runs from one slot and installs a new version into the other.

**Release build**:
A build meant for deployed rooms.

**Development build**:
A build made for the team's own development and testing. A deployed room should run a release build.
