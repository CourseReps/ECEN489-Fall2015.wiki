#Q Custom Plot

QCustomPlot is a Qt C++ widget for plotting and data visualization.  
  
##Feature  
* No further dependencies and is well documented  
* Focuses on making good looking, publication quality 2D plots, graphs and charts
* Offering high performance for realtime visualization applications  
  
QCustomPlot can export to various formats such as vectorized PDF files and rasterized images like PNG, JPG and BMP. All outputs look consistent across the supported formats. QCustomPlot is the solution for displaying of realtime data inside the application as well as producing high quality plots for other media.  
  
Have a look at the Setting Up and the Basic Plotting tutorials to get started.  

##Q Custom Plot Tutorials && Instructions
* Set Up
* Basic Plotting
* Example
* Caution

***

###Set Up

Download the QCP:

![](http://i61.tinypic.com/1zl9kkh.png)

Getting QCustomPlot to work with your application is very easy:  
* Get the latest version of QCustomPlot from the download section.  
* Use the qcustomplot.h and qcustomplot.cpp file like any other ordinary class file.  
  
###QtCreator User  
Right click on the root entry of your project in the left sidebar and choose Add Existing Files...
![](http://i58.tinypic.com/2mxr9rc.png)

In the appearing file dialog, select the qcustomplot.h and qcustomplot.cpp files, to add them to your project. If this is done, your project structure and .pro file should look something like this:  
![](http://i62.tinypic.com/a0w41u.png)  
If you are using Qt version 5.0 upwards, you need to add printsupport to the QT variable in your .pro file. In the case shown above, this is done after a greaterThan(QT_MAJOR_VERSION, 4) conditional.  

The project is now ready to use QCustomPlot. Place a regular QWidget on your form in the desired location. Right click on it and hit Promote to...  
![](http://i62.tinypic.com/2w3cdo9.png)  
![](http://i61.tinypic.com/6sx3xk.png)  

You won't see any immediate visual changes in QtCreator (or QtDesigner), but while running the application, you will see an empty plot with axes and grid lines.  

***

###Basic Plotting

1. First, you create a graph with QCustomPlot::addGraph.  
2. Then you assign the graph some data points (e.g. as a pair of QVector<double>s for x and y values) and define the look of the graph (line style, scatter symbol, color, line pen, scatter size, filling...).  
3. Finally, call QCustomPlot::replot. Note that replot will be called automatically when the widget is resized and when the built-in user interactions are triggered (e.g. dragging axis ranges with mouse and zooming with mouse wheel). 
**By default, QCustomPlot has four axes: xAxis, yAxis, xAxis2, yAxis2 of type QCPAxis, corresponding to the bottom, left, top and right axis. Their range (QCPAxis::setRange) defines which portion of the plot is currently visible.**

Here's a minimal example, customPlot is a pointer to the QCustomPlot widget:
![](http://i58.tinypic.com/1905f7.png)  

The output should look something like shown below:  
![](http://i58.tinypic.com/ngy4jb.png)  
***

###Example
![](http://i58.tinypic.com/2z7om7k.png)  
You can add dropdown menus to the window. Before doing this, the following 4 classes need to be included in the notepad.cpp file

* **#include < QFileDialog >**
* **#include < QFile >**
* **#include < QMessageBox >**
* **#include < QTextStream >**

Now follow the steps to add menu items and tool buttons to the main window.
1. Go to the Qt designer
2. Double click the text **Type Here**
3. Enter *File*
4. In the dropdown menu, enter **Open** and **Save**
5. Right click on an action and select **Go to slot > triggered()**

![](http://doc.qt.io/qt-5/images/gs3.png)

Edit the Open trigger slot in the notepad.cpp file to look like the following:

     void Notepad::on_actionOpen_triggered()
     {
         QString fileName = QFileDialog::getOpenFileName(this, tr("Open File"), QString(),
                 tr("Text Files (*.txt);;C++ Files (*.cpp *.h)"));

         if (!fileName.isEmpty()) {
             QFile file(fileName);
             if (!file.open(QIODevice::ReadOnly)) {
                 QMessageBox::critical(this, tr("Error"), tr("Could not open file"));
                 return;
             }
             QTextStream in(&file);
             ui->textEdit->setText(in.readAll());
             file.close();
         }
     }

Edit the Save trigger slot in the notepad.cpp file to look like the following:

     void Notepad::on_actionSave_triggered()
     {
         QString fileName = QFileDialog::getSaveFileName(this, tr("Save File"), QString(),
                 tr("Text Files (*.txt);;C++ Files (*.cpp *.h)"));

         if (!fileName.isEmpty()) {
             QFile file(fileName);
             if (!file.open(QIODevice::WriteOnly)) {
                 // error message
             } else {
                 QTextStream stream(&file);
                 stream << ui->textEdit->toPlainText();
                 stream.flush();
                 file.close();
             }
         }
     }


This creates two dialogs allowing the user to open and save information.

![](http://doc.qt.io/qt-5/images/gs4.png)  ![](http://doc.qt.io/qt-5/images/gs4.png)

***

###Building and Running the Project

You may build and run the project using through Qt Creator by selecting **Build > Build Project Notepad** or from a command line by adding the project file (___.pro) to the directory in which the .cpp is contained then inputing the following shell commands:

     qmake
     make

***

##References

* [Qt App. Development Website](http://www.qt.io/application-development/#section-6)
* [Qt Examples and Tutorials](http://doc.qt.io/qt-5/qtexamplesandtutorials.html)
* [Dowload Qt](http://www.qt.io/download-open-source/)