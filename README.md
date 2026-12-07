# TTU Thesis and Dissertation Updated Template

## Overview and Accreditation
This document structure builds off the thesis/dissertation template produced by Chris Monico, Department of Mathematics and Statistics, Texas Tech University (c.monico@ttu.edu) in March 2026, later modified by Michael L. Brown, Atmospheric Sciences Group, Texas Tech University (Michael.L.Brown@ttu.edu) with the responsible assistance of various LLMs, to match more of the structure and style provided in a previous template by Aaron Hill, formerly of the Atmospheric Sciences Group, Texas Tech University (aaron.hill@ttu.edu, template found on https://github.com/ahill818/ttuthesis_temp). This format is designed to meet the current (as of 7 December 2026) Texas Tech University Graduate School ETD accessibility guidelines (WCAG 2.1 AA PDF compliance), and, to the best of my knowledge, does meet these requirements, in addition to passing all non-manual checks in Adobe Acrobat Pro's PDF accessibility check. This template requires a switch from the default Overleaf compiler to the LuaLaTeX compiler and works with the latest version available on Overleaf as of 7 December 2026. Additionally, this template is designed to work with the 2026 version of TeX Live found in Overleaf. With regards to the use of LLMs in the creation of the class and LaTeX document templates, ethical procedures and human verification of produced code, and manual inspections of accessibility performance are used to limit any artifacts of using such assistance in building the codebase. As with any project, not every edge case can be accounted for, so this template is not a guaranteed drop-in solution for every situation. Should you have a question, please reach out and I can try to assist with a question or request.
 - Michael L. Brown, 7 December 2026                             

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
To properly use this template, download the Thesis_Template_TTU_MichaelBrown.zip folder and upload that folder (non-extracted) to a new project on Overleaf via the "existing project (.zip)" option. Open the project and navigate to the Settings menu (should be located on the bottom left of the screen). Inside Settings, navigate to the Compiler option and find the Compiler selector. Change the compiler option (I believe default is pdfLaTeX) to "LuaLaTeX". Also change the "TeX Live" version to 2026. You are ready to recompile (FROM SCRATCH! Select the down arrow next to the green recompile button to view options) the template and build off of it for your thesis/dissertation! The output.zip provided in this GitHub contains all output logs from the template (as of 7 December 2026) and is present as additional information.
