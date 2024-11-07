## Functions list

1. #### [outliers(df)](#outliers)
1. #### [bas_des_st(df,name,x,y,figsizex,figsizey,width = 0.2)](#bas_des_st)
1. #### [temptrends(df, date)](#temptrends)
1. #### [line_val(x_data, y_data)](#line_val)
1. #### [corrinterp(val)](#corrinterp)
1. #### [corr(df, name1, name2, a)](#corr)
1. #### [bar_val(data, xtick_labels)](#bar_val)
1. #### [arrow(df, ax, ystr, xnd,  txmult, txangle)](#arrow)



## Functions Usage 

<h3 id="outliers">
outliers(df)
</h3>

    Identify outliers in a dataset using the Interquartile Range (IQR) method.

    Parameters:
    ----------
    df : pandas.DataFrame or pandas.Series
        The data to analyze for outliers. This function assumes a single-column
        dataset or a numeric pandas Series.

    Returns:
    -------
    pandas.Series
        A Series containing values from the original dataset that are considered
        outliers. Outliers are defined as values less than Q1 - 1.5 * IQR or
        greater than Q3 + 1.5 * IQR, where Q1 and Q3 represent the 1st and 3rd
        quartiles, respectively.

<h3 id="bas_des_st">    
bas_des_st(df,name,x,y,figsizex,figsizey,width = 0.2)
</h3>

    Generate a descriptive statistical visualization of a specified column in a DataFrame,
    including outlier identification and overlay.

    Parameters:
    ----------
    df : pandas.DataFrame
        The input DataFrame containing the data to analyze.
    
    name : str
        The column name in the DataFrame for which to perform analysis and visualization.
    
    x : int
        Number of rows in the subplot grid layout.
    
    y : int
        Number of columns in the subplot grid layout.
    
    figsizex : float
        Width of the figure in inches.
    
    figsizey : float
        Height of the figure in inches.
    
    width : float, optional, default=0.2
        The width of the histogram bars.
    
    Returns:
    -------
    None
        Displays a plot with two subplots: one showing the data distribution,
        and another overlaying the outliers on the data distribution.

<h3 id="temptrends">    
temptrends(df, date)
</h3>

    Analyze the frequency of occurrences for each unique year in a specified date column
    of a DataFrame and return the years and their respective counts, sorted in descending
    order of frequency.

    Parameters:
    ----------
    df : pandas.DataFrame
        The input DataFrame containing the date information to analyze.

    date : str
        The column name in the DataFrame representing the date or year to analyze.

    Returns:
    -------
    tuple
        A tuple containing two lists:
        - dtsorted: List of unique years sorted by frequency in descending order.
        - nrel_sorted: List of counts corresponding to each year in dtsorted, also in descending order.

<h3 id="line_val">    
line_val(x_data, y_data)
</h3>

    Identify the x-value corresponding to the maximum y-value in a dataset and add a legend
    to a plot indicating the month with the highest release count.

    Parameters:
    ----------
    x_data : list
        A list of x-values, representing labels (e.g., months).
    
    y_data : list
        A list of y-values, representing data points corresponding to each x-value (e.g., release counts).

    Returns:
    -------
    None
        Adds a legend to the current plot indicating the x-value (e.g., month) with the highest y-value.
        The legend notes that the highest release count occurs in this month and suggests a trend of decreasing
        releases in subsequent months.

<h3 id="corrinterp">    
corrinterp(val)
</h3>

    Interpret the strength and direction of a correlation coefficient.

    Parameters:
    ----------
    val : float
        The correlation coefficient value to interpret. This value should be between -1 and 1.

    Returns:
    -------
    str
        A string describing the strength and direction of the correlation based on the input value:
        - "Perfect positive correlation" for r = 1
        - "Perfect negative correlation" for r = -1
        - "No correlation" for r = 0
        - "Weak positive correlation" for 0 < r < 0.3
        - "Moderate positive correlation" for 0.3 <= r < 0.7
        - "Strong positive correlation" for 0.7 <= r < 1
        - "Weak negative correlation" for -0.3 < r < 0
        - "Moderate negative correlation" for -0.7 <= r <= -0.3
        - "Strong negative correlation" for -1 < r <= -0.7

    Raises:
    ------
    ValueError:
        If the input is not a number between -1 and 1.

<h3 id="corr">    
corr(df, name1, name2, a)
</h3>

    Plot a scatter plot for two specified columns in a DataFrame and display their Pearson correlation
    with an interpretation on the plot.

    Parameters:
    ----------
    df : pandas.DataFrame
        The DataFrame containing the data to be analyzed.

    name1 : str
        The name of the first column to be used as the x-axis in the scatter plot.

    name2 : str
        The name of the second column to be used as the y-axis in the scatter plot.

    a : matplotlib.axes.Axes
        The matplotlib axes object where the scatter plot will be drawn.

    Returns:
    -------
    None
        Displays a scatter plot of the two columns, with the Pearson correlation coefficient and
        its interpretation as an annotation on the plot.

<h3 id="bar_val">    
bar_val(data, xtick_labels)
</h3>

    Annotate a bar chart with the values of each bar and add a legend for the highest bar,
    indicating it has the most popular value.

    Parameters:
    ----------
    data : list
        A list of matplotlib bar objects, typically obtained from a bar plot.
    
    xtick_labels : list
        A list of labels corresponding to each bar, used to identify the label for the highest bar.

    Returns:
    -------
    None
        Annotates each bar with its value and adds a legend to the highest bar, identifying it as the
        bar with the most popular or highest value.

<h3 id="arrow">    
arrow(df, ax, ystr, xnd, txmult, txangle)
</h3>

    Add an annotated arrow to indicate a trend in a line plot, along with a text label
    describing the trend direction.

    Parameters:
    ----------
    df : pandas.Series
        The data series to be plotted, from which the trend will be derived.
    
    ax : matplotlib.axes.Axes
        The matplotlib axes object where the arrow and annotation will be drawn.
    
    ystr : float
        The vertical offset to adjust the starting position of the arrow relative to
        the first value of the series.
    
    xnd : int
        The horizontal offset to adjust the ending x-coordinate of the arrow, positioned
        relative to the length of the series.
    
    txmult : float
        The multiplier applied to the midpoint y-coordinate for adjusting the text position.
    
    txangle : float
        The rotation angle for the text annotation in degrees.

    Returns:
    -------
    None
        Adds an arrow and annotation to the plot, indicating a "Decreasing trend."