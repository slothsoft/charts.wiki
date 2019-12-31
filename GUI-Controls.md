This library is supposed to run on potentially many GUI frameworks, all with similar features. They are documented here so no feature is forgotten in the next implementation. 

Example code for the frameworks can be found [here](https://github.com/slothsoft/charts/tree/master/examples/src/main/java).


| Feature | [SWT ChartControl](https://slothsoft.github.io/charts/de/slothsoft/charts/swt/ChartControl) |  [Swing ChartControl](https://slothsoft.github.io/charts/de/slothsoft/charts/swing/ChartControl) |
| ------- | ------------------------------------------------------------------------------ |------------------------------------------------------------------------------ |
| **1) Redraw on all changes** | ✅  |  ✅  |  
| **Move line chart via mouse** | ✅ ([Class](https://slothsoft.github.io/charts/de/slothsoft/charts/swt/MoveLineChartByMouseListener))  |  ✅ ([Class](https://slothsoft.github.io/charts/de/slothsoft/charts/swing/MoveLineChartByMouseListener))  | 
| **Click listener** | ✅ ([Example](https://github.com/slothsoft/charts/blob/master/examples/src/main/java/swt/SwtClickListenerExample.java))  | ✅ ([Example](https://github.com/slothsoft/charts/blob/master/examples/src/main/java/swing/SwingClickListenerExample.java))  |


###  1) Redraw on all changes

"Changes" include the following:

- resize of the control
- changes of the underlying model


