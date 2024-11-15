# Frequency Fingerprints - More details, background, credits

## What the program does
The Frequency Fingerprint totals up all the pitches of notes of the work, weighted by the number of times each note was played and how long it was held. You can then both hear and see the results. Average & most commonly played pitches are also shown.

It then plays all notes of the entire piece simultaneously, with notes that were played more often throughout the work louder, less frequent notes/pitches softer, and notes/pitches never played completely silent.

The result is a "chord" that sums up the entire piece - with notes of the chord louder or softer for more and less prominent notes of the work. You can listen to that chord below.

Graphs showing the waveform and a Frequency Histogram of the Frequency Fingerprint are also shown below.

In addition, the average pitch and weighted average pitch are calculated for each file.  (Average pitch counts only how many times each note is played, while weighted average also takes into account the duration each note is held. The Frequency Fingerprint also takes note duration into account.)

## Why
This project was spurred by a simple question by user u/oswaler on Reddit: *What is the average pitch in Beethoven's ninth symphony?*

That is a simple yet quite profound question - and it is not very easy to find an accurate answer.  User u/CptanPanic came to the rescue with code to count the notes in a MIDI file and find the average pitch.

I experimented with CptanPanic's code, and quickly realized it was possible to create a histogram of how often all notes up and down the frequency spectrum are played, and tally them into a big array.  Some of this was inspired by the [Humdrum Project](https://www.humdrum.org/), dedicated to creating tools for the computer analysis of music, which I have been following since the 1990s. For example, they have note-frequency histograms pre-calculated for a large number of works.

Finally, while implementing the ideas above, I happend to see code by Max B. that provided a simple way to turn a list of frequencies and amplitudes into a sound file.  That kind of a list is, of course, exactly what the note frequency lists that we were creating from MIDI files are.  

Putting all those ideas together is how Frequency Fingerprints were born.

A similar idea involves starting with a music recording, analyzing the sound file for frequencies over time, creating a similar list of note frequencies with magnitudes measuring how prominent the note was throughout the work, and then producing a Frequency Fingerprint directly from that audio file.

That project is underway with working code that provides as many or more interesting insights about an audio file as we are able to glean from the MIDI file.  See both the MIDI and Audio File versions of the code on the [Frequency Fingerprint Github Page](https://github.com/bhugh/FrequencyFingerprint).

User u/oswaler was inspired in his question by movie buffs who have spent time computing the "average color" of movies.  This [can](https://moviepalette.com/) [be](https://www.wired.com/2014/09/cinema-is-evolving/#:~:text=Cutting%20is%20also%20investigating%20the,decades%20since%20color%20was%20introduced.) [done](https://www.instagram.com/movieluts/reel/C379x1CCaOx/) [a](https://happycoding.io/gallery/movie-colors/) [few](https://www.reddit.com/r/dataisbeautiful/comments/3rb8zi/the_average_color_of_every_frame_of_a_given_movie/) [different](https://thecolorsofmotion.com/) [ways](https://github.com/christianp05/average-color-of-frame) - and is both interesting and sometimes quite insightful. The Frequency Fingerprint it designed to be a similar concept for music and audio. 

In particular, taking the Fingerprint of different sections or movements of a work and then playing through them quickly in sequence, is closely analagous to the typical approach to average color, where the average color of a frame, or a few frames, is computed. These frames are then arranged sequentially like a spectrum.

## Input files - MIDI
The input source for creating a Frequency Fingerprint is a MIDI file - or several files, which are processed in sequence.  

You can use this code to create Frequency Fingerprint of any musical work you like - any work for which a MIDI file is available. MIDI files for most works in the public domain are easily available - just search Google for "*Composer - name of work* + MIDI". 

So you can generate a Frequency Fingerprint for just about any musical work, piece, or song you like.

As mentioned above, a parallel project will allow you to create a Frequency Fingerprint from any audio file.

## Run the code here OR copy & experiment
You can run the code and generate Frequency Fingerprints from MIDI files using the sandbox version of the software.  It is hosted on Google's Colab server.  You can view the documentation, code, and sample output anonymously, but to run the code and generate your own Frequency Fingerprints, you will need to log in with a google account.  Then you can run the notebook and generate Fingerprints as outlined in the instructions at the very top.

You can also make a copy of the Notebook in your own Google Drive/Colab space (File/Save a Copy in Drive at the upper left).

Another option is to download this code and run the script locally (Python).  You'll need to install python and at least a couple of packages (*pip install mido*, *apt install python3-pyaudio*). It will probably take some work to adapt the program to run standalone - but you are welcome to do so.

## Credits & Resources

- [Frequency Fingerprint Github Page](https://github.com/bhugh/FrequencyFingerprint)

- The code to produce the waveform from frequencies and amplitudes was borrowed and modified from Max B. - https://www.kaggle.com/code/max398434434/generate-sound-from-frequencies-and-amplitudes

- Code to parse the MIDI file and calculate average pitch of the file was borrowed and modified from u/CptanPanic - https://www.reddit.com/r/classicalmusic/comments/1gpcjtd/comment/lwqda

- The [Humdrum Toolkit for computer analysis of music](https://www.humdrum.org/) and, particularly, [KernScores](https://kern.humdrum.org/), which collects electronic versions of many composers' scores in formats suitable for different types of analysis, and has a number of pre-calculated analyses - including text-format histograms of note frequency - available for many works.

- This entire project was spurred by a question on r/ClassicalMusic by u/oswaler: https://www.reddit.com/r/classicalmusic/comments/1gpcjtd/what_is_the_average_pitch_in_beethovens_ninth/