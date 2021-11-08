# The Matlab Files</A>
</H2>
## System requirements
	<LI>Matlab 4.2 or Matlab 5;
	<LI>the Seawater Matlab library of Phil Morgan (CSIRO Marine Research, Hobart, <A
 HREF="node5.html#morgan94">12</A>). This library can be downloaded via anonymous ftp to <FONT COLOR="#7C0418">ftp.ml.csiro.au</FONT> (192.67.12.100); the files are in
<FONT COLOR="#7C0418">/pub/morgan/seawater</FONT>. 
</UL>
<P>
<H3><A NAME="SECTION00412">Installing the files</A></H3>
<UL>
	<LI>Download the OMP analysis Matlab files from the  page <A HREF="node6.html">The Matlab code</A> of this user manual and place them into a directory/folder accessible to your Matlab path.
	<LI>Install Phil Morgan's Seawater library into your Matlab path.
 <LI>Check that everything is done and at the correct place; you should have the following files in your OMP directory:<P>
<CENTER><TABLE BORDER CELLPADDING=10>
	<TR>
			<TD>runomp2.m</TD> <TD>the startup window for OMP Analysis (calls one of omp2auto.m, omp2gui.m or omp2int.m);</TD>
	</TR>
	<TR>
			<TD>omp2auto.m</TD> <TD>the routine to run the analysis from a control file (calls omp2.m);</TD>
	</TR>
	<TR>
			<TD>omp2int.m</TD> <TD>the routine to run the analysis in interactive mode via the Matlab control window (calls omp2.m);</TD>
	</TR>
	<TR>
			<TD>omp2gui.m</TD> <TD>the routine to run the analysis in interactive mode via the graphical user interface (calls omp2.m);</TD>
	</TR>
<TR>
	<TD>omp2.m</TD> <TD>the core of the package which solves the overdetermined linear system of equations (may call contour2.m depending on user input);</TD>
	</TR>
<TR>
	<TD>contour2.m</TD> <TD>a routine to contour water mass fractions across a hydrographic section against pressure and distance between stations;</TD>
	</TR>
<TR>
	<TD>displtxt.m</TD> <TD>a text display routine used by runomp2.m and ompgui.m;</TD>
	</TR>
<TR>
	<TD>fontset.m</TD> <TD>a small routine which sets font type and font size for text display and can be edited to suit your monitor;</TD>
	</TR>
<TR>
	<TD>helpomp.m</TD> <TD>displays help for runomp2.m;</TD>
	</TR>
<TR>
	<TD>helpint.m</TD> <TD>displays help for omp2gui.m;</TD>
	</TR>
	<TR>
	<TD>incontr2.m</TD> <TD>the default control file used by omp2auto.m which can be copied and edited to change run parameters;</TD>
	</TR>
<TR>
	<TD>qwt2.m</TD> <TD>the list of water type definitions used by all routines which can be copied and edited to suit your application requirements;</TD>
	</TR>
<TR>
	<TD>norm_qwt.m</TD> <TD>a routine to convert the source water type information from qwt2.m into a matrix;</TD>
	</TR>
<TR>
	<TD>def_sources.m</TD> <TD>a routine to determine source water types for water masses of the thermocline;</TD>
	</TR>
<TR>
<TD>nansum.m</TD> <TD>a Matltab routine by Phil Morgan which builds sums ignoring NaNs;</TD>
	</TR>
<TR>
	<TD>statns2.m</TD> <TD>a routine to sort water type results from omp2.m and residuals, latitude and longitude into increasing pressure and produce new arrays which can be studied as individual stations.</TD>
	</TR>
<TR>
	<TD>displvar.m</TD> <TD>a routine which displays individual stations from output produced by statns2.m.</TD>
	</TR>
<TR>
	<TD>sortomp2.m</TD> <TD>a routine which sorts water type results and residuals, latitude and longitude into increasing pressure and writes the data as sections into ASCII files in a format which is recognized by Transform (Spyglass/Fortner) and Noesys (Fortner) and useful for other graphing software.</TD>
	</TR>
<TR>
	<TD>sortwrt.m</TD> <TD>a routine used by sortomp2.m to store individual data types  (required for compatibility with OMP Analysis version 1).</TD>
	</TR>
<TR>
	<TD>drswitch.m</TD> <TD>a routine used by omp2.m to allow a change of directory during program execution.</TD>
	</TR>
<TR>
	<TD>testdata.mat</TD><TD>the default data file used to test run omp2auto.m, omp2gui.m and omp2int.m;</TD>
	</TR>
<TR>
	<TD>testwght.mat</TD><TD>the default weights and Redfield ratios used to test run omp2auto.m, omp2gui.m and omp2int.m;</TD>
	</TR>
<TR>
	<TD>testlevels.mat</TD><TD>the default depth levels used by sortomp2.m;</TD>
	</TR>
</TABLE></CENTER>
<P>
  <LI>Do a test run to check that the package uses a font appropriate for you machine: Open Matlab and type the command <FONT COLOR="#7C0418"><B>runomp2</B></FONT> in the command window. If the font is too large, text in the title window may extend beyond the screen size and not be visible. If the font is too small, the text will only use a fraction of the allocated text area and be hardly readable. This can be corrected by opening the routine <FONT COLOR="#7C0418"><B>fontset.m</B></FONT> and selecting or setting a different font with different sizes. Normal text uses the font size <FONT COLOR="#7C0418"><B>ftz</B></FONT>, superscripts, subscripts and some figure annotations use the font size <FONT COLOR="#7C0418"><B>fts</B></FONT>.
</UL>

<HR WIDTH=200 ALIGN=LEFT NOSHADE>
<H2><A NAME="SECTION0042">
Analyzing Data</A>
</H2>
The OMP analysis package is set up to be used for the analysis of hydrographic sections and requires appropriate data arrangement. The easiest way to explain how to set up data for your own analysis is by way of example. We therefore now proceed to analyse data from the eastern 
Indian Ocean step by step. We assume initially that no biogeochemical changes occur along the mixing path of the water masses and the classical OMP analysis is applicable. We then expand the analysis by allowing biogeochemical changes. In a final step we include potential vorticity.

<P>
The hydrographic structure in the example region, the eastern troipcal Indian Ocean, is dominated by two water masses in the thermocline,
Indian Central Water (ICW) and the water mass of the Indonesian Throughflow known as Australasian 
Mediterranean Water (AAMW), which meet and mix here. We therefore assume to see 
an intense frontal structure in the upper few hundred metres above a diffuse signal from Antarctic Intermediate Water. A simple salinity section will show us this immediately, but for some reason we are interested in quantifying the fractions of individual water masses, say to resolve the effects of mixing
on a CFC distribution.<P>
The water masses of the permanent thermocline (in this case ICW and AAMW) cover a wide depth (temperature) 
range and must therefore be represented by 2 source water types each. AAIW is more uniform in its formation region and can be represented by a single water type. Depending on the depth range of interest we thus require at least 4 and possibly 5 water types for the analysis.


<P>
<HR WIDTH=200 ALIGN=LEFT NOSHADE> 
<H3><A NAME="SECTION00421"></A>Data format and names of variables
</H3><HR WIDTH=200 ALIGN=LEFT NOSHADE> 
The OMP Analysis Matlab package defines certain names for certain variables. There are two ways to link your data to the Matlab routines. You can edit the routines so that they accept your data name definitions, or you can translate your data into a file which uses the standard variable names of the OMP Analysis Matlab routines. We strongly recommend the latter procedure; editing all routines is cumbersome, and you are bound to miss a few statements which use defined names of variables.<P>
The variables used in the OMP Analysis Matlab package and their defined names are listed below:
<CENTER><TABLE BORDER CELLPADDING=10>
	<TR>
			<TD>lat</TD><TD>latitude:  <FONT COLOR="#EB0000">essential</FONT></TD>
</TR>
<TR>
<TD>long</TD><TD>longitude: <FONT COLOR="#EB0000">essential</FONT></TD>
</TR>
<TR>
<TD>press</TD><TD>pressure:  <FONT COLOR="#EB0000">essential</FONT></TD>
</TR>
<TR>
<TD>sal</TD><TD>salinity:  <FONT COLOR="#EB0000">essential</FONT></TD>
</TR>
<TR>
<TD>temp</TD><TD>temperature: <FONT COLOR="#EB0000">essential</FONT> unless potential temperature is supplied</TD>
</TR>
<TR>
<TD>ptemp</TD><TD>potential temperature: optional (will be calculated if not supplied)</TD>
</TR>
<TR>
<TD>pdens</TD><TD>potential density: optional (will be calculated if not supplied)</TD>
</TR>
<TR>
<TD>oxy</TD><TD>oxygen: optional</TD>
</TR>
<TR>
<TD>ph</TD><TD>phosphate: optional</TD>
</TR>
<TR>
<TD>ni</TD><TD>nitrate: optional</TD>
</TR>
<TR>
<TD>si</TD><TD>silicate: optional</TD>
</TR>
<TR>
<TD>pvort</TD><TD>10<SUP>8</SUP> * potential vorticity: optional (will be calculated if requested)</TD>
</TR>
<TR>
<TD>comment</TD><TD>data comments (region, cruise, date etsc): optional</TD>
</TR>
</TABLE></CENTER>
<P>

The listed data have to be supplied as a <FONT COLOR="#7C0418">.mat</FONT> file. To prepare your data as a <FONT COLOR="#7C0418">.mat</FONT> file, arrage them as a plain ASCII file with one variable per column, load the ASCII file from the Matlab command window and save all variables into a <FONT COLOR="#7C0418">.mat</FONT> file. (See the page <A HREF="node6.html">The Matlab code</A> of this manual if you do not know how to do this.) Data gaps should be filled with a dummy value of -9 or less. If you include potential vorticity in your data it must be multiplied by 10<SUP>8</SUP>. If you do not include potential vorticity but want the program to calculate it, pressure has to increase for every station (no duplicate samples at identical depths, no data from up casts).
<P>
<HR WIDTH=200 ALIGN=LEFT NOSHADE> 
<H3><A NAME="SECTION00422">
Defining the source water types</A>
</H3><HR WIDTH=200 ALIGN=LEFT NOSHADE> 
The water type definitions are stored in the Matlab routine <B><FONT COLOR="#7C0418">qwt2.m</FONT></B> which you may have to edit for use. (We recommend that you duplicate <B><FONT COLOR="#7C0418">qwt2.m</FONT></B> and save it under a different name, so that you can return to the original <B><FONT COLOR="#7C0418">qwt2.m</FONT></B> for a test run, should problems occur.) Each line in the data block of <B><FONT COLOR="#7C0418">qwt2.m</FONT></B> identifies one water type. Here is the code of <B><FONT COLOR="#7C0418">qwt2.m</FONT></B>:<P>

<PRE> % wm(1:5)   = ' AAMW'; %                      first row
 % wm(6:10)  = ' AAMW'; %                      second row
 % wm(11:15) = '  ICW'; %upper, first set      third row
 % wm(16:20) = '  ICW'; %lower, first set      forth row
 % wm(21:25) = '  ICW'; %upper, second set     fifth row
 % wm(26:30) = '  ICW'; %lower, second set     sixth row
 % wm(31:35) = ' AAIW'; %                      seventh row
 % wm(36:40) = '  IEW'; %                      eigth row

all=[...

%  The following lines define the water types. The order of parameters is
%  ptemp    sal      oxy    PO4     NO3    Si    mass   pvort
%  Note: potential vorticity is multiplied by 10*8.

  10       34.56      91    2.1    30     40     1.0    0.03;...  %1 lower AAMW
  16.4     34.55     100    1.4    19     25     1.0    1.12;...  %2 upper AAMW  
   9       34.65     260    1.1    15      5     1.0    0.03;...  %3 lower ICW, first set
  18       35.8      230    0       0      0.5   1.0    0.05;...  %4 upper ICW, first set
   9       34.72     209    1.47   20      5     1.0    0.03;...   %5 lower ICW, second set
  14.35    35.4      224    0.6     6.5    0.5   1.0    0.05;...  %6 upper ICW, second set
   4.5     34.35     210    2.2    32     35     1.0    0.30;...  %7 AAIW
   8.5     35         60    2.5    35     60     1.0    0.04;...  %8 IEW

];

G1=all(wm_row,:)';
allsize = size(all);</PRE>
<P>
There is one water mass name for each water type definition row. Each name has to consist of exactly 5 letters including blanks; DO NOT CHANGE THE LENGTH unless you want to edit the main program <B><FONT COLOR="#7C0418">omp2.m</FONT></B>, too!<P>

 NOTES:<P>
<OL>
	<LI>You can store more than one water type definition for a water mass and select which one you want to use at run time. This example file demonstrates this by offering two definitions for ICW. Calling qwt2([1 2 3 4]) activates rows 1, 2, 3, and 4 (AAMW and the first ICW set); calling qwt2([1 2 5 6]) activates row 1, 2, 5, and 6 (AAMW and the second ICW set).
	<LI>You can use this function to build up your own inventory of water type definitions by including definitions for the Atlantic (NACW, SACW, MedW etc.) and other oceans (AAIW, AABW etc.). This will allow you to run OMP analysis for any ocean region by selecting the appropriate rows in the function call.
	<LI> Water types with identical names define water masses by property-property relationships (e.g. in the thermocline); their contributions will be added to all contributions of water masses with the same name. For example, the call qwt2([1 2 3 4 7]) will produce three results, AAMW (added from 1 and 2), ICW (added from 3 and 4) and AAIW. For this to work all water types with identical names for which you want contributions added in the result have to be called in an uninterrupted sequence. (For example, calling qwt2([1 2 7]) will add the AAMW contributions, calling qwt2([1 7 2]) will not.)
	<LI>Water type definitions for potential vorticity are multiplied by a factor of 10<SUP>8</SUP>.
</OL>

The actual parameter values for source water types can be found by reference to the literature or preferably by reference to observations from the water mass formation regions. The usual procedure is to plot all parameters against temperature for data in the source 
region of the water masses (Figure <A HREF="node4.html#def">3.1</A>). 
This is done under the assumption that temperature is the important stratification parameter. (In polar regions this is not necessarily the best choice.) The example data set <I>testdata</I> covers only one source region 
(the AAMW source region) but lies outside the source regions of ICW and AAIW, so we took the two AAMW water type definitions from the <I>testdata</I> file and the ICW and AAIW water type definitions from the literature.<P>
The water type definition for Antarctic Intermediate Water (AAIW) is relatively easy to find by identifying the AAIW salinity minimum and determining all other parameters at that salinity. The definition of Australasian Mediterranean Water (AAMW) and Indian Central Water (ICW) relies on a linear approximation of the property-property relationships across the thermocline and can be determined by a best linear fit procedure. To determine the temperature range with approximately linear relationships between 
<B>all</B> parameters, we used the Matlab script <FONT COLOR="#7C0418">polyfit.m</FONT>. 
It delivers (with the script <FONT COLOR="#7C0418">polyval.m</FONT>) an error estimate of the fit as well. 
This error can be useful in detecting the upper and lower 
limit of linear parameter behavior as well as to calculate the weights for the OMP analysis (see section <A HREF="node3.html#SECTION0032">2.2</A>).
<BR>


<P>
<BR>
<DIV ALIGN="CENTER"><A NAME="def">&#160;</A><A NAME="426">&#160;</A>
<TABLE WIDTH="50%">
<CAPTION><STRONG>Figure 3.1:</STRONG>
Plot of all parameters used in the OMP analysis example 
  relative to temperature (<IMG
 WIDTH="13" HEIGHT="16" ALIGN="BOTTOM" BORDER="0"
 SRC="img1.gif"
 ALT="$\bullet $">). The lines indicate the linear fit obtained 
  from the Matlab <FONT COLOR="#7C0418">polyfit.m</FONT> script. (Note: The figure was produced from OMP Analysis version 1.0 and may vary slightly from results obtained with the testdata of this version.)</CAPTION>
<TR><TD> 
<!-- MATH: $\includegraphics[width=14cm]{def_plots.eps}$ -->
<IMG
 WIDTH="636" HEIGHT="534" ALIGN="BOTTOM" BORDER="0"
 SRC="img36.gif"
 ALT="\includegraphics[width=14cm]{def_plots.eps}"></TD></TR>
</TABLE>
</DIV>
<BR>
<P>
The Matlab routine <FONT COLOR="#7C0418">def_sources.m</FONT> can be used to find water types in the permanent thermocline in this manner. Table 3.1 shows an example of this calculation for one thermocline water mass (AAMW).
<P>
<BR>
<DIV ALIGN="CENTER"><A NAME="428">&#160;</A>
<TABLE>
<CAPTION><STRONG>Table 3.1:</STRONG>
 Parameter values obtained  in the AAMW source region. </CAPTION>
<TR><TD>
<DIV ALIGN="CENTER">
<TABLE CELLPADDING=3 BORDER="1" ALIGN="CENTER">
<TR><TD ALIGN="CENTER" COLSPAN=4>Results from linear regression in source region of AAMW. 
<FONT COLOR="tomato">(Note: The given values and the following figures are produced from OMP 
Analysis version 1.0 and may vary slightly from results obtained with the source_data of 
this version.)</FONT></TD>
</TR>
<TR><TD ALIGN="LEFT">Parameter</TD>
<TD ALIGN="RIGHT">upper SWT</TD>
<TD ALIGN="RIGHT">lower SWT</TD>
<TD ALIGN="RIGHT">mean(<FONT FACE="Symbol">d</FONT><SUB>j</SUB>)</TD>
</TR>
<TR><TD ALIGN="LEFT">Temperature &#176;C</TD>
<TD ALIGN="RIGHT">16.4</TD>
<TD ALIGN="RIGHT">10.0</TD>
<TD ALIGN="RIGHT">-</TD>
</TR>
<TR><TD ALIGN="LEFT">Salinity</TD>
<TD ALIGN="RIGHT">34.55</TD>
<TD ALIGN="RIGHT">34.56</TD>
<TD ALIGN="RIGHT">0.0046</TD>
</TR>
<TR><TD ALIGN="LEFT">O<SUB>2</SUB> <FONT FACE="Symbol">m</FONT>mol&nbsp;kg<SUP>-1</SUP></TD>
<TD ALIGN="RIGHT">100.0</TD>
<TD ALIGN="RIGHT">91.0</TD>
<TD ALIGN="RIGHT">2.85</TD>
</TR>
<TR><TD ALIGN="LEFT">PO<SUB>4</SUB> <FONT FACE="Symbol">m</FONT>mol&nbsp;kg<SUP>-1</SUP></TD>
<TD ALIGN="RIGHT">1.4</TD>
<TD ALIGN="RIGHT">2.1</TD>
<TD ALIGN="RIGHT">0.149</TD>
</TR>
<TR><TD ALIGN="LEFT">NO<SUB>3</SUB> <FONT FACE="Symbol">m</FONT>mol&nbsp;kg<SUP>-1</SUP></TD>
<TD ALIGN="RIGHT">19.0</TD>
<TD ALIGN="RIGHT">30.0</TD>
<TD ALIGN="RIGHT">2.037</TD>
</TR>
</TABLE></DIV></TD></TR>
</TABLE>
</DIV>
<BR>

<P>
The water type definitions or source water types <I>G</I><SUB><I>ji</I></SUB> for a thermocline water mass are then given by the end points of the lines in Figure <A HREF="node4.html#def">3.1</A> (listed for AAMW in Table 3.1).
All other points on these lines are also source water types; together with <FONT FACE="Symbol">d</FONT><SUB>j</SUB> they define the water mass completely. OMP analysis handles this situation by mathematically representing all source water types on the lines as mixtures from the two source water types at the end of the lines.<P>
Figure <A HREF="node4.html#para">3.2</A> compares the data set given by <I>testdata</I> (from OMP Analysis version 1.0) with the water mass definitions for AAMW and ICW thus obtained. Note that no data points come close to the ICW definition because its formation region is far away from the region covered by the observations.

<P>
<DIV ALIGN="CENTER"><A NAME="para">&#160;</A><A NAME="429">&#160;</A>
<TABLE WIDTH="50%">
<CAPTION><STRONG>Figure 3.2:</STRONG>
The data from the <I>testdata</I> data set of version 1.0 (<IMG
 WIDTH="13" HEIGHT="16" ALIGN="BOTTOM" BORDER="0"
 SRC="img1.gif"
 ALT="$\bullet $">)
and the definitions of AAMW and ICW.</CAPTION>
<TR><TD> 
<!-- MATH: $\includegraphics[width=14cm]{para_plots.eps}$ -->
<IMG
 WIDTH="636" HEIGHT="509" ALIGN="BOTTOM" BORDER="0"
 SRC="img42.gif"
 ALT="\includegraphics[width=14cm]{para_plots.eps}"></TD></TR>
</TABLE>
</DIV>
<BR>
<P>
<HR WIDTH=200 ALIGN=LEFT NOSHADE> 
<H3><A NAME="SECTION00423">
Determining the weights and setting the Redfield ratios</A></H3>
<HR WIDTH=200 ALIGN=LEFT NOSHADE> 
The weights are stored in the file <I>testwght</I>, together with the Redfield ratios. You will most likely have to calculate your own weights and store them in a file of the same structure. You can see the content of <I>testwght</I> by issuing the command <FONT COLOR="#7C0418"><B>load testwght</B></FONT> in the Matlab command window and checking the variables <FONT COLOR="#7C0418"><B>Wx</B></FONT> and <FONT COLOR="#7C0418"><B>ratio</B></FONT>. The supplied file <I>testwght</I> contains
<P>
<CENTER><TABLE CELLPADDING=5 CELLSPACING=5 BORDER=1>
	<TR>
			<TD><PRE>Wx =

    24     0     0     0     0     0     0     0
     0    24     0     0     0     0     0     0
     0     0     7     0     0     0     0     0
     0     0     0     2     0     0     0     0
     0     0     0     0     2     0     0     0
     0     0     0     0     0     2     0     0
     0     0     0     0     0     0    24     0
     0     0     0     0     0     0     0    24</PRE></TD>
 <TD VALIGN=TOP><PRE>ratio =

   0  0  -170 1 16 40  0   0</PRE></TD>
	</TR>
</TABLE></CENTER>
<P>
Weights and Redfield ratios are given in the order
<OL>
	<LI>potential temperature
	<LI>salinity
	<LI>oxygen
	<LI>phosphate
	<LI>nitrate
	<LI>silicate
	<LI>mass conservation
	<LI>potential vorticity
</OL>
They have to be supplied for<B> all</B> parameters <B>in the correct order</B>, regardless of which parameters you intend to use. In other words <FONT COLOR="#7C0418"><B>Wx</B></FONT> is always of size 8x8 and <FONT COLOR="#7C0418"><B>ratio</B></FONT> always contains 8 numbers. The main program will select the correct weights and Redfield ratios for your variables and discard the others. This feature allows you to store weights and Redfield ratios for different analysis runs in the same file.<P>
In our example the weights are calculated from the mean variance of the linear fit to the data in the source region,
related to the  variance in the source water type matrix (calculated with the 'stdG' output 
from <FONT COLOR="#7C0418"><B>norm_qwt.m</B></FONT>; see section <A HREF="node3.html#SECTION0032">2.2</A> for details).  
Column 4 in table <A HREF="#428">3.1</A> summarizes the so calculated values.
With the weighting formula (see section <A HREF="node3.html#SECTION0032">2.2</A> for details) we 
obtain the weights for each parameter. Mass conservation is usually given the same weight as the weight of the parameter with the highest weight, but other choices are of course possible. <P>

Weights for water masses represented by a single source water type are calculated from the variability around that point in parameter space.<P>
The Redfield ratios given in <I>testwght</I> are suggestions based on our best understanding of the Indian Ocean thermocline. Without doubt you  will have to make your own decision on the most correct Redfield ratios.
<HR WIDTH=200 ALIGN=LEFT NOSHADE><BR>
<H3><A NAME="SECTION00424"></A>
Running the analysis
</H3>
<HR WIDTH=200 ALIGN=LEFT NOSHADE><BR>

When you prepared a data file of type .mat, edited <FONT COLOR="#7C0418"><B>qwt2.m</B></FONT> with the correct water types and set up a weight and Redfield ratio file in the manner described for <I>testwght</I>, you are ready to proceed to OMP analysis.<P>
Run the script <FONT COLOR="#7C0418"><B>runomp2.m</B></FONT> (type the command <FONT COLOR="#7C0418"><B>runomp2</B></FONT> in the command window). The OMP Analysis title screen will appear. It gives you the choice of running the analysis automatically  from a control file, interactively from a graphical user interface, or interactively through the command window. You can select either of the interactive choices and enter the names of your files in response when prompted. If you want to run the analysis in automatic mode you have to prepare a control script which contains automatic answers to the various prompts that occur at run time. The default control script is <FONT COLOR="#7C0418"><B>incontr2.m</B></FONT>, which looks like this:<P>
<PRE>% Set type of OMP analysis by placing/deleting comment (%) sign:
 OMP = 'cla'; % classical OMP analysis
%OMP = 'ext'; % extended OMP analysis

% Define the file which contains the data by replacing the word testdata:
dataset = 'testdata';

% Set upper and lower limit of the analysis range (pressure in dbar):
uplimit = 0;
lolimit = 6000;

% Select/deselect potential vorticity by setting switchpot to 'y' or 'n':
switchpot = 'n';

% Select/deselect variables by setting corresponding switches to 'y' or 'n':
iox = 'y'; % oxygen switch
iph = 'y'; %phosphate switch
ini = 'y'; % nitrate switch
isi = 'n'; %silicate switch

% Define the file which contains the weights and Redfield ratios
% by replacing the word testwght: 
weightset = 'testwght';

% Set the total number of water masses to be included in the analysis
wm = 4;

%  Select the water type numbers (rows in the water type matrix)
% (The square brackets have to contain wm numbers):

qwt_pos = [1 2 3 4];</PRE><P>
The script is more or less self-explanatory. We suggest that you save <FONT COLOR="#7C0418"><B>incontr2.m</B></FONT> under a different name before you edit it to your requirements. That way you can always return to the default test run to verify that your programs are working correctly.<P>

When you run the analysis you will see a progress report in the command window, followed by a summary of your run which lists all file names, weights, water types and Redfield ratios used. The program then pauses, allowing you to review the run. Pressing any key produces a plot of the mass conservation residual as a function of potential density, giving you a rough indication of the quality of your solution. Further output in the form of water mass fractions against depth is produced on demand.
