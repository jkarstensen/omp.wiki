# Welcome to the omp wiki!

## Introduction
The knowledge of exact mixing fractions of water masses in the ocean
is necessary for various applications, especially in the analysis of transient
tracer fields or biogeochemical cycling. The distribution of tracers is
controlled by a combination of transport processes associated with the
oceanic circulation and mixing and by reactive processes associated with
the major biogeochemical cycles (<A HREF="node5.html#Chester90">3</A>).
To evaluate the distribution of nutrients and tracers in the sea one
has to resolve effects of mixing and of biogeochemical cycling. OMP analysis
is a tool to analyse the water mass mixture in a water sample by calculating the contributions from the original water masses (so called source water masses) to the sample.

<P>The program package described in this manual is version 2.0 of an easy-to-use suite of Matlab routines to perform OMP analysis. Because the package is under constant development we ask you to inform us if you are using it and to join the OMP User Group for receiving update and bug reports:

<CENTER>&nbsp;</CENTER>
Water mass analysis was introduced  by Jacobsen (<A HREF="node5.html#Jacobsen27">5</A>) in 1927 as a graphical method to determine mixing coefficients in a temperature-salinity (T/S) diagram and extended in 1935 by W&uuml;st (<A HREF="node5.html#Wuest35">19</A>), who developed his &quot;core-layer&quot;
method as a tool for studying the oceanic circulation. An extension
of T/S diagram techniques followed in the 1980s when Tomczak (<A NAME="tex2html71" HREF="node5.html#Tomczak81a">15</A>) introduced Multiparameter Analysis by adding oxygen and nutrients as additional quasi-conservative parameters, assuming that biogeochemical changes of these parameters are neglibible. Several investigators developed this idea further into an overdetermined problem now known as Optimum Multiparameter (OMP) analysis.<P>
OMP analysis is capable of resolving water mass mixing on regional scales and has become a standard
tool in oceanography. Several applications have successfully analysed
water mass structures with OMP analysis.

<P>This manual is structured as follows: 
After a short excursion into OMP
analysis theory, the Matlab routines and their use are described. This is followed by a detailed description of the format required for data input. To assist with the first use of OMP analysis, the package comes with a
test dataset from the Indian Ocean and a step-by-step description of its use in running the programs.


***
## Basics and Classical OMP Analysis

This page gives a short review of the theory of OMP analysis; more detailed treatment can be found in (Mackas et al 1987, Tomczak 1989, Karstensen98, Hupe and Kasrtensen 2000).

<P>
OMP analysis is based on a simple model of linear mixing. It assumes that all water mass properties undergo the same mixing process, ie their mixing coefficients are identical (as this is the case in turbulent mixing). Their distribution in space can therefore be determined through a linear set of mixing equations.<P>

The starting point of OMP analysis are observations of water mass parameters (such as temperature, salinity, oxygen etc). From these observations OMP analysis tries to determine the contributions from predefined source water types (SWT) which represent the parameter values of the &quot;unmixed&quot;  source water masses. Mathematically OMP analysis is an inversion of an overdetermined system, performed individually for each observation point. All data points to be analyzed should therefore be located &quot;downstream&quot; from the source water masses, in other words on the spreading path of the water masses.<P>

The SWT contributions or fractions <I>x</I><SUB><I>i</I></SUB> for each data point 
are obtained by finding the best linear mixing combination in parameter space
defined by temperature, salinity, oxygen, nutrients and other possible water mass properties which minimizes the residuals in a non-negative least squares sense (Lawson 1974). The solution includes two physically realistic constraints: 
<OL>
	<LI>The contributions from all sources must add up to 100%, and 
	<LI>all contributions have to be non-negative. 
</OL>

<P>
As an example we assume a mixing situation which involves four source water types and an observational data set which consists of the five parameters temperature, salinity, oxygen, phosphate and nitrate. The linear system of mixing equations which is the basis of classical OMP analysis (<A NAME="tex2html97" HREF="node5.html#Mackas87">10</A>; <A NAME="tex2html98" HREF="node5.html#Tomczak89">18</A>)
is then given by<P>


<CENTER><IMG WIDTH="454" HEIGHT="137" SRC="img2.gif"></CENTER>

<P>
where the observed values of temperature<FONT COLOR="#7C0418"> T<SUB>obs</SUB></FONT> , salinity <FONT COLOR="#7C0418">S<SUB>obs</SUB></FONT> , oxygen <FONT COLOR="#7C0418">O<SUB>2,obs</SUB></FONT> ,
phosphate <FONT COLOR="#7C0418">PO<SUB>4,obs</SUB></FONT> and nitrate <FONT COLOR="#7C0418">NO<SUB>3,obs</SUB></FONT> with their respective residuals <FONT COLOR="#7C0418">R</FONT>
define the columns on the right-hand side. The values <FONT COLOR="#7C0418">T<SUB>i</SUB></FONT> , <FONT COLOR="#7C0418">S<SUB>i</SUB></FONT> ,<FONT COLOR="#7C0418"> O<SUB>2,i</SUB></FONT> , <FONT COLOR="#7C0418">PO<SUB>4,obs</SUB>
</FONT> and  <FONT COLOR="#7C0418">NO<SUB>4,i</SUB></FONT> (i = 1, ..., 4) represent the predetermined (known) parameter values of the four source water types for each parameter.  The last row expresses the condition of mass conservation.<P>
The above system of equations can be written in matrix notation as<P>

<CENTER><FONT COLOR="#7C0418"  SIZE="+1"><B>G&nbsp;x = d + R</B></FONT></CENTER>

where <FONT COLOR="#7C0418"><B>G</B></FONT> is the source water type matrix, <FONT COLOR="#7C0418"><B>d</B></FONT> is the vector of observational data, 
<FONT COLOR="#7C0418"><B>R</B></FONT> is the vector of  residuals of the fit and<FONT COLOR="#7C0418"> <B>x</B></FONT> is the unknown solution vector of the source water type fractions. 

<P>

<H1><A NAME="SECTION0032">&#160;</A>
<BR>
Normalization and Weighting of the System
</H1>
To find a solution to the system of equations, a normalization (<FONT COLOR="#7C0418"><B>G'</B></FONT>) of the source water 
type matrix (<FONT COLOR="#7C0418"><B>G</B></FONT>) is necessary in order to make parameters of incommensurable units 
comparable (<A
 HREF="node5.html#Tomczak89">18</A>). 
This is achieved by normalizing the elements in <FONT COLOR="#7C0418"><B>G</B></FONT> by the total range of each parameter in <FONT COLOR="#7C0418"><B>G</B></FONT>.
If <I>j</I> indicates the row index (<I>j</I>&nbsp;=&nbsp;1,&nbsp;...,&nbsp;<I>m</I>-1, with <I>m</I>-1 the number of observational parameters) and <I>i</I> the column index (<I>i</I>&nbsp;=&nbsp;1,&nbsp;...,&nbsp;<I>n</I>, with <I>n</I> the number of unknowns), we can obtain the normalized system (<FONT COLOR="#7C0418"><B>G</B><SUB>ji</SUB>'</FONT>) as:<P>

<CENTER><IMG WIDTH="153" HEIGHT="34" SRC="img11.gif"></CENTER>
<P>

Here, <IMG WIDTH="25" HEIGHT="38" ALIGN="MIDDLE" BORDER="0" SRC="img12.gif"> is the mean source water type of one parameter <I>j</I> calculated as:<P>

<CENTER><IMG WIDTH="125" HEIGHT="55" SRC="img13.gif"></CENTER><P>

and <FONT COLOR="#7C0418" FACE="Symbol"><B>s</B></FONT><FONT COLOR="#7C0418"><SUB><B><I>j</I></B></SUB></FONT> is the standard deviation within each row, which is<P>

<CENTER><IMG WIDTH="202" HEIGHT="65" SRC="img15.gif"></CENTER><P>

The normalized variables are nondimensional, with zero mean and display a variation of order 1.<P>

Normalization makes all parameters commensurable but does not necessarily make them all equally reliable for OMP analysis. Some parameters are difficult to measure and have a low instrumental or analytical accuracy; others may vary more in time and space than others and are therefore associated with high environmental variability.  To account for these differences between parameters, all parameters are weighted.<P>

Various procedures can  be used to determine appropriate weights.  <I>Tomczak and Large</I> (<A NAME="tex2html96"
 HREF="node5.html#Tomczak89">18</A>) obtained weights by relating each parameter variance in the source  water matrix <FONT COLOR="#7C0418"><I><B>G</B></I></FONT> to a measure of the variance in the source region. They use the largest variance of the 
parameter in the source region <FONT COLOR="#7C0418" FACE="Symbol"><B>d</B></FONT><FONT COLOR="#7C0418"><SUB><B><I>j</I>&nbsp;max</B></SUB></FONT> to obtain<P>

<CENTER><IMG SRC="img17.gif" WIDTH=118 HEIGHT=34></CENTER><P>

Weighting procedures based on covariances between tracers due to variability of the source water types can be found in <I>Mackas et al.</I> (<A NAME="tex2html95"
 HREF="node5.html#Mackas87">10</A>). 
In our example we will use a mean variance in the source region obtained from the Matlab script <I>polyval.m</I>.

<P>

<H1><A NAME="SECTION0033">&#160;
<BR>
Extended OMP Analysis
</H1>
Classical OMP analysis assumes that all parameters can be regarded as quasi-conservative, ie not influenced by biogeochemical processes. This approach is acceptable if the analysis is confined to a limited ocean region, such as an oceanic front, and the source water types are defined from data obtained in close vicinity. If the analysis is concerned with water mass structures on basin-wide scales, or if the source water types are to represent conditions in water mass formation regions remote from the region under investigation,
biogeochemical changes can no longer be disregarded and have to be included in the analysis.<P>

One way of accounting for biogeochemical processes is to convert non-conservative parameters into conservative parameters by introducing the &quot;preformed&quot; nutrients <FONT COLOR="#7C0418"><B>PO</B></FONT> and <FONT COLOR="#7C0418"><B>NO</B></FONT> (<A
 HREF="node5.html#Broecker74">2</A>; <A NAME="tex2html99"
 HREF="node5.html#You96">20</A>; <A NAME="tex2html100"
 HREF="node5.html#You93">21</A>). The same is achieved by adding another column to the water type matrix  <FONT COLOR="#7C0418"><B>G</B></FONT> which represents the 
biogeochemical transfer  (<A HREF="node5.html#Karstensen98">6</A>). The advantage of doing this is that the changes in the biogeochemical parameter field are obtained as an additional output from the analysis and that this information can be used to determine water mass age distributions. 
In both cases the rank of the matrix, compared with classical OMP analysis
(section <A HREF="node3.html#omp:class">2.1</A>) is reduced by one; in the case of <FONT COLOR="#7C0418"><B>PO</B></FONT> and <FONT COLOR="#7C0418"><B>NO</B></FONT> because the oxygen information is used for the calculation of the two conservative parameters and therefore no longer available for the system of mixing equations, in the case of extended OMP analysis because the new unknown <FONT COLOR="#7C0418"><B><FONT FACE="Symbol">D</FONT>P</B></FONT> is added to resolve the biogeochemical changes:<P>

<CENTER><IMG WIDTH="436" HEIGHT="159" SRC="img19.gif"></CENTER><P>

The first two rows are the mixing equations for the two conservative parameters temperature and salinity which, not being affected by biogeochemistry, have zeros as their biogeochemical terms; the next four rows are the mixing equations for the nonconservative parameters oxygen and nutrients, and the last row expresses the condition of mass conservation.

<P>
The new column on the left-hand side contains the Redfield ratios <FONT COLOR="#7C0418"><B>r<SUB>O/P</SUB></B></FONT>,<FONT COLOR="#7C0418"><B> r<SUB>N/P</SUB></B></FONT> and<FONT COLOR="#7C0418"><B> r<SUB>Si/P</SUB></B></FONT>, all referenced to phosphate, with <FONT COLOR="#7C0418"><B><FONT FACE="Symbol">D</FONT>P</B></FONT> the amount of biogeochemical 
change in phosphate (<A NAME="tex2html101"
 HREF="node5.html#Anderson94">1</A>; <A NAME="tex2html102"
 HREF="node5.html#Redfield63">13</A>).
Adding this column to the system of equations takes care of
changes in source water type definitions due to biogeochemical influences (Figure 2.1).<P>
<CENTER>
<TABLE CELLPADDING=5 CELLSPACING=5 BORDER=5 WIDTH=560>
	<TR>
			<TD><CENTER><B>Figure 2.1:</B>
A sketch of mixing in the oceanic thermocline displayed in different
parameter subspaces: (left) in a parameter subspace of two conservative
parameters and (right) in a parameter subspace defined by one conservative and
one nonconservative parameter.</CENTER></TD>
	</TR>
	<TR>
			<TD><CENTER><IMG SRC="img23.gif" WIDTH=552 HEIGHT=227></CENTER></TD>
	</TR>
</TABLE>
</CENTER>
<P>
Figure 2.1 demonstrates the effect of introducing Redfield ratios with an example from the permanent thermocline where most water masses are described by a line defined through two water types. The mixing process between two water masses is then formally given
by contributions from four source water types (<FONT COLOR="#7C0418"><B>SWT<SUB>1</SUB></B></FONT>, <FONT COLOR="#7C0418"><B>SWT<SUB>2</SUB></B></FONT>, <FONT COLOR="#7C0418"><B>SWT<SUB>3</SUB></B></FONT> and <FONT COLOR="#7C0418"><B>SWT<SUB>4</SUB></B></FONT>).
All points on the line between <FONT COLOR="#7C0418"><B>SWT<SUB>1</SUB></B></FONT> and <FONT COLOR="#7C0418"><B>SWT<SUB>2</SUB></B></FONT> form water mass <FONT COLOR="#7C0418"><B>A</B></FONT>, all points on the line between <FONT COLOR="#7C0418"><B>SWT<SUB>3</SUB></B></FONT> and <FONT COLOR="#7C0418"><B>SWT<SUB>4</SUB></B></FONT> form water mass <FONT COLOR="#7C0418"><B>B</B></FONT>.  The four SWT contributions are found by a simultaneous solution in all parameter spaces (<A
 HREF="node5.html#Lawson74">8</A>). Figure 2.1 demonstrates how
the extended OMP analysis proceeds in the case of two subspace combinations of conservative and nonconservative parameters. For two conservative
parameters (left diagram), OMP analysis determines the contributions from
all four SWTs directly. The contributions from <FONT COLOR="#7C0418"><B>SWT<SUB>1</SUB></B></FONT> and <FONT COLOR="#7C0418"><B>SWT<SUB>2</SUB></B></FONT> are added to represent the mixing fraction from water mass <FONT COLOR="#7C0418"><B>A</B></FONT>; the contributions from <FONT COLOR="#7C0418"><B>SWT<SUB>3</SUB></B></FONT> and <FONT COLOR="#7C0418"><B>SWT<SUB>4</SUB></B></FONT> represent the contribution from water mass <FONT COLOR="#7C0418"><B>B</B></FONT>. Mathematically the contributions from water mass <FONT COLOR="#7C0418"><B>A</B></FONT> and <FONT COLOR="#7C0418"><B>B</B></FONT> can be separated into contributions from their respective water types; graphically their contributions are found on the two lines between their respective SWTs and indicated as solid circles. 
The observational data <FONT COLOR="#7C0418"><B>data<SUB>obs</SUB></B></FONT> represent the result of mixing between water masses <FONT COLOR="#7C0418"><B>A</B></FONT> and <FONT COLOR="#7C0418"><B>B</B></FONT> along the dashed line.<P>

For a non-conservative parameter (right diagram) the observational data
<FONT COLOR="#7C0418"><B>data<SUB>obs</SUB></B></FONT>
are also affected by biogeochemical processes. Introducing the Redfield ratio into the system of equations separates these effects from the conservative mixing solution, replacing the
observational data <FONT COLOR="#7C0418"><B>data<SUB>obs</SUB></B></FONT>
by the corrected values <FONT COLOR="#7C0418"><B>data<SUB>org</SUB></B></FONT>.

<P>
We normalize the elements of <FONT COLOR="#7C0418"><B>G<SUB>ext</SUB></B></FONT> in the extended OMP analysis in two stages: <BR>
<OL>
	<LI>the elements in <FONT COLOR="#7C0418"><B>G</B></FONT> without the additional column are normalized as described in section 
<A HREF="node3.html#norm:weig">2.2</A>. 
	<LI>the Redfield ratios are normalized by relating them to the parameter/normalized-parameter range:<P>
<IMG WIDTH="286" HEIGHT="51" SRC="img29.gif">
<P>

Here, the normalized ratio <FONT COLOR="#7C0418"><B>r<SUB>para/P</SUB>'</B></FONT>
is obtained by relating the SWT values 
for <I>j</I>-th parameter of the classical OMP analysis (<FONT COLOR="#7C0418"><B>G<SUB>j</SUB></B></FONT>) to the normalized classical 
SWT values (<FONT COLOR="#7C0418"><B>G'<SUB>j</SUB></B></FONT>) multiplied by the Redfield ratio <FONT COLOR="#7C0418"><B>r<SUB>para/P</SUB></B></FONT>. 
</OL>
<P>
<H1><A NAME="SECTION0034">Using Potential Vorticity as a Water Mass Tracer</A></H1>
Potential vorticity is a property of the oceanic flow field and can be used to impose dynamic constraints on the mixing process. If, for example, we accept that the flow field is in quasi-geostrophic equilibrium we can make use of the principle of conservation of potential vorticity and include it in the system of equations as an additional conservative tracer. In a continuously stratified system in geostrophic equilibrium potential vorticity <FONT COLOR="#7C0418"><B>PV</B></FONT> can be shown to be given by<P>

<CENTER><FONT COLOR="#7C0418"><B>PV</B></FONT> = <FONT COLOR="#7C0418"><B>N<SUP>2</SUP> f / g</B></FONT></CENTER><P>
with <FONT COLOR="#7C0418"><B>N</B></FONT> the Brunt - V&auml;is&auml;l&auml; frequency,  <FONT COLOR="#7C0418"><B>f</B></FONT> the Coriolis frequency and <FONT COLOR="#7C0418"><B>g</B></FONT> the acceleration of gravity. In principle, this quantity can be evaluated from the temperature and salinity information supplied with the data, and the OMP analysis package includes the option to have potential vorticity calculated from the supplied data set. This is, however, not necessarily the most appropriate option. Data sets for OMP analysis are based on bottle data and therefore usually widely spaced along the vertical, which gives the calculation of the vertical density gradient (required for the calculation of <FONT COLOR="#7C0418"><B>N</B></FONT>) from bottle data a somewhat low resolution.<P>
Modern bottle data are usually collected from a CTD/rosette unit, and an alternative procedure could be to use the CTD temperature and salinity data for the calculation of potential vorticity and select the values found at the depth of the bottle data for inclusion in OMP analysis. This requires a separate calculation of potential vorticity from the CTD data before the OMP analysis package can be used. Potential vorticity then has to be supplied as one variable in the data set. (The OMP analysis package automatically checks for the presence of potential vorticity in the data set and only calculates potential vorticity from the bottle data if required. This is fully documented in the run summary at the end of the program run.)<P>
As with all other parameters, the usefulness of potential vorticity depends crucially on the correct water type definitions, which cannot be found from the literature at present. Some investigative work is therefore required before potential vorticity can be included as another water mass tracer. This work may well go beyond the simple definition of source water type values. Here are a few aspects to consider, based on first experience.<P>
Potential vorticity is a first-derivative quantity. (It includes the vertical density gradient.) This makes it a noisy quantity. Some filtering is usually necessary before it can be used as a tracer. Calculating potential vorticity from bottle data is equivalent to filtering. Potential vorticity derived from CTD data and filtered over a depth interval of 30 - 50 m does not differ all that much from potential vorticity derived from bottle data.<P>
Potential vorticity as defined here changes its sign at the equator:  When a water mass crosses the equator, the density structure remains more or less unchanged, which means that the Brunt - V&auml;is&auml;l&auml; frequency remains the same; but the Coriolis parameter changes its sign. This leads to a conundrum: How can a water mass change the sign of its potential vorticity? The answer is to be found in equatorial dynamics, which assigns an important role to relative vorticity and frictional effects. These aspects will be taken up in one of the next International WOCE Newsletters. In the meantime, please note that OMP Version 2 uses the <FONT COLOR="#EB0000">absolute value of potential vorticity</FONT> in all calculations.<P>
Within the constraints of these remarks, first experience shows that the inclusion of potential vorticity in OMP analysis adds another tracer without degrading the result. This suggests that geostrophy and the OMP mixing model can be combined into a unified description of the oceanic water mass structure.
