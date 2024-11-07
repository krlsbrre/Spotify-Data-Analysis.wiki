## Functions list
- outliers(df)
- bas_des_st(df,name,x,y,figsizex,figsizey,width = 0.2)
- temptrends(df, date)
- line_val(x_data, y_data)
- corrinterp(val)
- corr(df, name1, name2, a)
- bar_val(data, xtick_labels)
- arrow(df, ax, ystr, xnd,  txmult, txangle)

## Documentation

### outliers(df)
    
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
    
