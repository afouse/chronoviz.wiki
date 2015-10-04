<ul>
<li><a href="#data-general">General Information</a></li>
<li><a href="#data-csv">CSV Files</a></li>
<li><a href="#data-transcript">Transcript Data</a></li>
<li><a href="#data-other">Other Data Types</a></li>
</ul>
<h3><a name="data-general"></a>General Information</h3>
<p>In ChronoViz, data is imported in the form of <em>data sets</em>, which are associated with <em>data sources</em>. For most cases, a data source is a single file on the disk, which may contain multiple potential data sets.</p>
<p>To import data, you can either click on the &#8220;Add Data&#8221; button in the toolbar or select &#8220;Import Data&hellip;&#8221; from the File menu. If no other data is already imported, you will be asked to select a file, otherwise a window will open with the last data source used. To open a new data source file, click the &#8220;New Data Source&hellip;&#8221; button at the top of the window.</p>
<p>Once a data source is loaded, you will be presented with a list of data variables in the data source, as shown in the example below. At the left of this window are two columns of checkboxes. <em>Active</em> means that the data is loaded into the system but not displayed (for example, to be used with computational analysis). Check the appropriate boxes next to the data variables that you wish to import, make sure the appropriate data types are set, then click &#8220;OK&#8221; at the bottom of the window. If you'd like, you can double-click on the &#8220;Data Label&#8221; to give the data set a different name.
</p>
<p>Depending on the data source, the options under &#8220;Data Type&#8221; may vary. Some of the possible options include:</p>
<ul>
<li>Time Series: The data is imported as a series of time/value data points, and displayed as a time series graph on a timeline.</li>
<li>Geographic Longitude/Geographic Latitude: The data is imported as a series of time-coded geographic positions, and displayed as a path on a map. <em>Note:</em> Be sure to specify two data columns, one for latitude and one for longitude.</li>
<li>Annotation: An annotation is created at the time specified by the time column with the text content for that data column.</li>
</ul>
<p>In the example below, a GPS log in the form of a CSV file is the data source, and the latitude and longitude have been specified to be imported.</p>

![ChronoViz Data Import Window](http://chronoviz.com/images/dataimport.png)

<h3><a name="data-csv"></a>CSV Files</h3>
<p>The most general purpose data type that is supported is CSV, or comma-separated value, files. These are text files containing data in rows and columns, with the columns separated by commas. Microsoft Excel, along with many computational analysis programs, supports reading and writing CSV files.</p>
<p>When you import a CSV file, you will need to specify how time is coded. There are three options:</p>
<ol>
<li>None: There is no time coding, and the data will be evenly distributed across the current time duration in ChronoViz.</li>
<li>Real/Absolute: Times are encoded at absolute times, possibly with a Date column. If there is no Date, then times are assumed to be on the same day as the rest of the data.</li>
<li>Relative: Times are in seconds (or fractions of seconds) from the beginning of the data set.</li>
</ol>
<p>Select the appropriate option for your data set, and also make sure that the correct column is indicated for the time column.</p>

<h3><a name="data-transcript"></a>Transcript Data</h3>

<p>Transcripts can be imported in the form of <a href="http://www.inqscribe.com/">InqScribe</a> files. To import an InqScribe file, either click on the &#8220;Add Data&#8221; button in the toolbar or select &#8220;Import Data…&#8221; from the File menu. After you select the InqScribe file, you will be presented with the option to select two types of data to display, which are described below. After you check the appropriate boxes, click &#8220;OK&#8221; and the data will be displayed. </p>

<ul>
<li><p><em>Transcript Data:</em> This presents a window of the transcript in a form similar to its appearance in InqScribe, as a page of formatted text with time codes. With this display, any of the text can be selected to move to that point in the video. This display will also follow the time point if it is moved in another way, such as from the timeline.</p></li>
<li><p><em>Annotations:</em> This will create new annotations that correspond to each entry in the transcript. The annotations will be assigned categories that represent each speaker, and will be color-coded and aligned on the timeline.</p></li>
</ul>

<p>When annotations from the transcript are first placed on the timeline, they usually appear just as colored boxes. However, if you increase the size of the timeline and zoom in, the content of the part of the transcript represented by those annotations will be visible.</p>

<h3><a name="data-other"></a>Other Data Types</h3>

<p>ChronoViz also supports several other types of data, which will be described in more detail in a future version of this document:</p>

<ul>
<li>Image Sequences, displayed in the same manner as a movie.</li>
<li>Digital Pen data, displayed as a page of notes and as annotations on the timeline.</li>
</ul>

<p>These types of data can be imported from the following data types:</p>

<ul>
<li>Microsoft SenseCam logs</li>
<li>Digital Pen data from the UCSD Ethnographer++ system. Please see the <a href="penInstructionsWeb.html">ChronoViz Digital Pen and Paper Integration Guide</a> for more information.</li>
</ul>

<h2><a name="media"></a>Importing and Aligning Additional Video or Sounds Files</h2>

<p>Additional video and audio files can be shown and aligned. To load a secondary video or audio file, go to &#8220;Import Data&hellip;&#8221; under the <em>File</em> menu.</p>

<p>To align the new video, first find an appropriate point in the main video that will serve as a match for something in the new video. Then, click the button labelled &#8220;Adjust Alignment&#8221; underneath the new video. Clicking this button will let you move the position of the new video independently of the main video, and you should find the frame that matches the one shown in the main video. When you are done, click &#8220;Save Alignment&#8221;.</p>

<p>When you load in an audio file, a new timeline with an amplitude graph of the audio will appear. To align the audio, right-click (or control-click) on the amplitude graph at a point that matches the current time point shown in the main video, and select &#8220;Align to playhead&#8221;</p>

<p>If you already know the offset (in seconds) of an audio or video file, you can enter it by selecting &#8220;Linked Files&hellip;&#8221; under the <em>File</em> menu, and double-clicking on the offset number for that file.</p>