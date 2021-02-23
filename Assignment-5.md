##1.Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).

I plotted Garage Area vs Sale Price by: 
    plt.scatter(train.GarageArea, train.SalePrice)
    plt.xlabel('Garage Area')
    plt.ylabel('Sale Price')
    plt.show()
Then I removed outlier data and replotted the graph with the anomalies removed:
    remove_outliers = train['GarageArea'] >= 100
    train = train[remove_outliers]
    remove_outliers = train['GarageArea'] <= 1000
    train = train[remove_outliers]
    remove_outliers = train['SalePrice'] <= 500000
    train = train[remove_outliers]
    plt.scatter(train.GarageArea, train.SalePrice)
    plt.xlabel('Garage Area')
    plt.ylabel('Sale Price')
    plt.show() 
Scatterplot after anomalies removed:
![image](https://user-images.githubusercontent.com/54555320/108806374-23f0d880-7567-11eb-9f9e-e1057c7842e6.png)

##2.Create Multiple Regression for the “Restaurant Revenue Prediction” dataset.
Linear Regression model:
    y = np.log(train.revenue)
    x = data.drop(['revenue'], axis=1)
    from sklearn.model_selection import train_test_split
    X_train, X_test, y_train, y_test = train_test_split(x, y, random_state=42, test_size=.33)
    from sklearn import linear_model
    lrl = linear_model.LinearRegression()
    model = lrl.fit(X_train, y_train)
Evaluate the model using R2 and RMSE:
    print("R2 is:", model.score(X_test, y_test))
    prediction = model.predict(X_test)
    from sklearn.metrics import mean_squared_error
    print("RMSE is:", mean_squared_error(y_test, prediction))
##3.Find top 5most correlated features to the target label(revenue) and then build a model on top of those 5 features.
Found top 5 correlated features(excluding revenue):
    numeric_features = train.select_dtypes(include=[np.number])
    corr = numeric_features.corr()
    print(corr['revenue'].sort_values(ascending=False)[:6], '\n')
Model using the top 5 correlated features:
    y = np.log(train.revenue)
    x = data[['P2', 'P28', 'P6', 'P21', 'P11']]
    from sklearn.model_selection import train_test_split
    X_train, X_test, y_train, y_test = train_test_split(x, y, random_state=42, test_size=.33)
    from sklearn import linear_model
    lrl = linear_model.LinearRegression()
    model = lrl.fit(X_train, y_train)
Evaluate model again using R2 and RMSE:
    print("R2 is:", model.score(X_test, y_test))
    prediction = model.predict(X_test)
    from sklearn.metrics import mean_squared_error

    print("RMSE is:", mean_squared_error(y_test, prediction))
Output showing the evaluation of the first model vs. the evaluation of the second model:
![image](https://user-images.githubusercontent.com/54555320/108806731-1f78ef80-7568-11eb-8d05-104be56777d4.png)
