Just checked in a change to spectrum_calc so that it picks up the correct path to the physics constants file.
Now I'm seeing a problem with Greek fonts in some of the spectrum plots.

Greek fonts seems to be a bug in IDL 8.3 where once the axis goes into exponential notation then symbol font is used for everything else from then on. Version 8.4 doesn't have the bug (nor version 6.3, I don't have other versions to check with). On Freia do "module swap idl/08.4".
File idlbug.pro exhibits the bug in 8.3.
