# Welcome to the ControlBreak wiki!

## Background

Many years ago I developed a prototype of this module, which was inspired by features found in 4GL reporting languages tracing back to the days of RPG.  At the time it was mainly a learning exercise in coding perl modules, and though I intended to release it to CPAN I had a full time job and never found the time.

Fast forward to 2019 and I find myself retired and becoming interested in climate and weather.  So, as a hobby project, I began developing a script for accessing weather data from the Global Historical Climatology Network (GHCN) database that is maintained by National Oceanic and Atmospheric research Agency (NOAA).

Three years and lots of evolution later, I figure it's time to repackage the script as a set of modules and application scripts and release it to CPAN.  The bundle consists of a set of library modules and two applications, called ghcn_fetch and ghcn_extremes.  The former retrieves weather data based on selection criteria.  The latter can process that data and find extreme heat or cold waves.

To write ghcn_extremes I needed to do some control break processing.  At first I just dusted of my ancient ControlBreak module and used it.  But as I was trying to make all this code as good as it should be for CPAN, I decided it was time to take another run at it.  Moreoever, ControlBreak deserved to be a separate module, not a module within the new GHCN module collection I was preparing.  So releasing it first was important.  That way, it could become a prerequisite to GHCN.

## Inspired to use Object::Pad

Another inspiration behind rewriting ControlBreak was to make use of Paul Evan's module Object::Pad.  I've used Moose and Moo with some success, but I recently gave Object::Pad a whirl and love it -- warts and all.  The OO syntax is clean and simple.  For the most part, it works like a charm -- the only drawback being that because it uses syntax filters typos can sometimes lead to a lot of unnecessary error messages.  Nonetheless, I see this syntax as the direction of perl OO and figure that once these features are moved into perl itself these error reporting issues will go away.  In the meantime, it's been fun to experiment with a proper-looking perl OO syntax.

If you haven't tried Object::Pad, I recommend you give it a go.

## Examples in the POD and in the test cases

I've provided some use cases in the POD documentation, but you can also glean some from the test cases.  Specifically:

* 07_synopsis.t replicates the example in the Synopsis section of the POD
* 08_count_runs.t shows how to count consecutive sequences of identical numbers
* 08_eof.t shows how to deal with end of file without repeating the code for your control break actions
* 09_end_of_list.t is similar to 08_eof.t except is data is read from a list rather than a file
