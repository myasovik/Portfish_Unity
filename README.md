Portfish
========

Portfish - .Net port of Stockfish (UCI chess engine)

In this fork was slightly adjusted to work with Unity.

0. Introduction
---------------

Portfish is the .Net port of Stockfish, functionally equal to Stockfish 2012 may 27, commit 0412f4a1ee.
All features of the original version are present, except search and debug logging is stripped.
The fastest builds are 4.0 x64 and 4.5 x64.
Also in this fork were removed version comands that were overlap with unity and was updated loop not to exit if no commands were passed.


1. Motivation
---------------

Portfish was created to serve as a free and powerful chess engine for platforms that does not support
or have only limited support for C engines - e.g. Silverlight and Windows Phone.
It is/was also motivated to see what performance ratio is achievable after conversion, it is obviously
a lot slower than the original Stockfish. Ratio should be around 1:2,7 when running on a Windows desktop
and more when running on Linux with Mono support.
Portfish is not meant to be a clone or competitor of Stockfish in any way.


2. Files
--------

This distribution of Portfish consists of the following files:

  * Readme.md, the file you are currently reading.

  * src/Copying.txt, a text file containing the GNU General Public
    License.

  * src/, a subdirectory containing the full source code.
    For further information about how to compile Portfish yourself
    read section 4 below.


3. Compiling it yourself
------------------------

* Copy all files from src folder into Unit for example /Assets/PortFish/
* Create class based on IPlag interface to read and write from engine
* Create a thread:
      engineThread = new Thread(EngineThread);
      engineThread.IsBackground = true;
      engineThread.Start();
* Create EngineThred function to start engine:
      engine = new Portfish.Engine();
      engine.Run(new string[0]);


5. Terms of use
---------------

Portfish is free, and distributed under the GNU General Public License
(GPL). Essentially, this means that you are free to do almost exactly
what you want with the program, including distributing it among your
friends, making it available for download from your web site, selling
it (either by itself or as part of some bigger software package), or
using it as the starting point for a software project of your own.

The only real limitation is that whenever you distribute Portfish in
some way, you must always include the full source code, or a pointer
to where the source code can be found. If you make any changes to the
source code, these changes must also be made available under the GPL.

For full details, read the copy of the GPL found in the file named
Copying.txt.