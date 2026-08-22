# TTU Thesis and Dissertation Updated Template

## Overview and Accreditation
This document structure builds off the thesis/dissertation template produced by Chris Monico, Department of Mathematics and Statistics, Texas Tech University (c.monico@ttu.edu) in March 2026, later modified by Michael L. Brown, Atmospheric Sciences Group, Texas Tech University (Michael.L.Brown@ttu.edu) with the assistance of LLMs, to match more of the structure and style provided in a previous template by Aaron Hill, formerly of the Atmospheric Sciences Group, Texas Tech University (aaron.hill@ttu.edu, now affiliated with the University of Oklahoma, ahill@ou.edu). This format is designed to match the PDF accessibility performance of the template made by Chris Monico, and needs to be compiled via LuaLaTex and TeX Live 2025 version, and works with the version available in Overleaf as of July 13th, 2026. In regards to the utilization of LLMs in the creation of this template, ethical procedures were followed with human verification of the code and inspection of the compiled document, though not every edge case has been accounted for, as well as consideration for unique LaTeX syntax quirks that can and will likely be encountered.  
 - Michael L. Brown, August 21st, 2026                              

Original documentation/comments; note several significant changes have been made to this template beyond either the Chris Monico or the Aaron Hill versions of the document.

 TTU Mathematics and Statistics (Chris Monico) Version:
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


Previous TTU ATMO Thesis Template (Aaron Hill)
 - Please view the GitHub repository found at https://github.com/ahill818/ttuthesis_temp for details on the previous version.

## Usage and Version Details
To properly use this template, download the Thesis_Template_TTU_MichaelBrown.zip folder and upload that folder (non-extracted) to a new project on Overleaf via the "existing project (.zip)" option. Open the project and navigate to the Settings menu (should be located on the bottom left of the screen). Inside Settings, navigate to the Compiler option and find the Compiler selector. Change the compiler option (I believe default is pdfLaTeX) to "LuaLaTeX". Also change the "TeX Live" version to 2025. You are ready to recompile (FROM SCRATCH! Select the down arrow next to the green recompile button to view options) the template and build off of it for your thesis/dissertation! The output.zip provided in this GitHub contains all output logs from the template (as of August 21st, 2026) and is present as additional information.
