## Short Disclaimer
This page is a feeble attempt to explain the practicality and general convenience of the make command and the makefile used to direct tell the command what to "make", and how to "make" it. To find much clearer and far more detailed documentation on this topic, please consult the [GNU make manual.](https://www.gnu.org/software/make/manual/make.html)

# Make
Make is a tool often distributed with a C++ compiler that is used for build automation and managing dependencies within a project. What does that even mean? 🐳 I'm glad you asked. It takes on the responsibility of knowing what files ( *.cpp, *.h *.o) need to be compiled or recompiled in order to generate an up-to-date version of the desired program. 