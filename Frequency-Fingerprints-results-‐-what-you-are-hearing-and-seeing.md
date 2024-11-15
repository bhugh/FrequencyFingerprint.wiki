Below is a description of what you see in the results of the MIDI version of Frequency Fingerprints. The Audio File version is similar but adds a few additional components.

*   For each separate file you upload, these results are shown:
 * **Average pitch** - calculated two ways: A simple count of notes played, or a weighted count taking into consideration how long the note was held
 * **Most commonly played note**
 * **A control box to play the sound file of the Frequency Fingerprint.** You can play the sound from your browser, or click the three dots menu to save the file.
 * **A graphical display of the Frequency Fingerprint** showing relative frequency of each note played in the MIDI file.  This is also the frequency graph (Fourier Transform) of the Frequency Fingerprint sound. See below for more info.
 * **A graph showing a short snippet of the waveform of of the Fingerprint**
*   At the very end of the output is **a longer sound file playing the Frequency Fingerprints for each of your MIDI files in sequence.**

## How a Frequency Fingerprint sound file and graph are created
The code simply tallies each note played in the MIDI file - including how long it was held. 

The result is a long list of every note from A0 to C8 and a total of how many times it was played - or more precisely, how much time in total each note was played.

Those values are then interpreted as sound frequencies - each frequency being louder or softer in proportion to how many times that note was played.

The Frequency Fingerprint sound file is created by creating a tone at each of those frequencies.  The tone is very loud for the notes that were played a lot, soft for those notes played less frequently, and silent for any notes never played.  All those tones are then combined - played all together at once - to create the Frequency Fingerprint sound file.

We can then take that sound and analyze its frequencies. That is the graphical version of the Frequency Fingerprint that you see.

## What is the waveform?
The waveform shown is simply a graph showing short snippet of the Frequency Fingerprint sound's waveform.

It is zoomed in to show a very short time interval, so that you can see the details of the waveform more clearly.

## What the Frequency Fingerprint tells you and why it is interesting
A Frequency Fingerprint is interesting on its own and gives you some high-level insight into a piece of music.

Which notes are played more often?  Which are never played?  Which areas of the sound spectrum are used most often, and which rarely or never?

In particular, there is almost always one note - occasionally two or three - that is clearly played far more often than the others.  Then there is a group of 3-4 notes just below that, and then 8-12 notes below those. So of all the musical notes there are, usually just a handful play the most important roles in any piece.

In tonal musical styles, you can usually pick out the dominant (5th degree of the scale) which is almost always the most frequenctly played note, and the tonic (1st degree of the scale).  

In other musical styles, the frequency at which various notes are played can give insight into which scales or tonal schemes are being used, and which notes within them are playing the most important roles.

You will note that the human vocal range is generally where most notes in most musical styles are located.  It is interesting to see which exact areas of the pitch spectrum are being used in a particular work

For example, some works will focus more in the lower (tenor or baritone) range, while others are more centered on Middle C, and others more focused on the upper/soprano ranges. And it is very common to see a bifurcation: Heavy emphasis on bass - often quite low bass - and then in the soprano region.

Which tessatura or tessaturas a particular piece focuses on is, again, one of the most basic facts about the piece that shapes our perception and reception of it.

So these basic facts and statistics about the pitches used in a work is very, very basic information about any musical work - but for that very reason, the insights from seeing and hearing the Frequency Fingerprint can be pretty profound.  Before the advent of computers, it was not easy to calculate or view such basic information about a piece.

In addition, the sonic version of the Frequency Fingerprint gives a way to instantly grasp and perceive a kind of summary of the entire work.

## Analyzing several pieces or movements

The Frequency Fingerprint is and interesting and useful concept on its own.  But comparing the Fingerprints of different music is even more revealing.

You can generate and compare Fingerprints for different movements of a single work, different sections within a single work, different pieces by the same composer, works of different composers, and works of different styles and time periods.

For example, listening to (and viewing) the Fingerprint of each movement of a symphony, suite, sonata, set of pieces, tracks on a recording, or other works meant to be heard in succession is often very insightful.

Viewing the fingerprints of different sections of a work can also be insightful: For example, breaking a sonata form movement into different MIDI files for exposition, development, and recapitulation can yield interesting insights.  Other subdivisions are possible as well: First theme, second theme, and so on.

When you choose MIDI files for analysis in this software, you can choose several files at once. They will be processed in the order chosen.  You may need to rename the files, or re-sort your directory (for example, add 1, 2, 3, 4... to the beginning of the filenames, then sort the directory by name), so that the files are listed in order and will be processed in the order you wish.

At the very end of the results, a sound file is created that plays all the Fingerprints of each file uploaded, in quick succession.  This is often the best way to get the overview of, for example, a multimovement work that is most helpful and insightful.
