# TTU Thesis and Dissertation Updated Template

This document structure builds off the thesis/dissertation template produced by Chris Monico, Department of Mathematics and Statistics, Texas Tech University (c.monico@ttu.edu) in March 2026, later modified by Michael L. Brown, Atmospheric Sciences Group, Texas Tech University (Michael.L.Brown@ttu.edu) with the assistance of LLMs, to match more of the structure and style provided in a previous template by Aaron Hill, formerly of the Atmospheric Sciences Group, Texas Tech University (aaron.hill@ttu.edu). This format is designed to match the PDF accessibility performance of the template made by Chris Monico, and needs to be compiled via LuaLaTex, and works with the version available in Overleaf as of July 13th, 2026. In regards to the utilization of LLMs in the creation of this template, ethical procedures were followed with human verification of the code and inspection of the compiled document, though edge cases not accounted for, as well as unique LaTex syntax quirks can and will likely be encountered.  
 - Michael L. Brown, July 13th 2026                              

Original documentation/comments; note several significant changes have been made to this class beyond either the Chris Monico or the Aaron Hill versions of the document

 v. 1.22, 3/5/2026, CJM : Fixed \section, \subsection, \subsubsection def's. 
        There was a problem which didn't present itself 
        until a document goes down to the subsection level.

 v. 1.21, 2/27/2026, CJM : 
   * Made a few very minor tweaks for accessibility and consistency.
   * Redefined the \appendix command to drastically simplify
     creation of appendices. Before, the template file instructed
     folks to use \chapter*{} (blank), and do everything else
     manually. Nevermind being a PITA, that meant that one could
     not properly label and reference appendices, which can now be done.
     The old way was also very error-prone, because titles had
     to be identically typed multiple times.

 v. 1.20 ~ 2007 was written by Robert (Bob) Byerly,
 from TTU Dept. Mathematics & Statistics.
