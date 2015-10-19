
# medAbstractProcess 

`medAbstractProcess` is defined in the medCore layer. It's the base class of all process used in medInria.

Here is the header of `medAbstractProcess`

```c++
class medAbstractParameter;

struct MEDCORE_EXPORT medProcessDetails
{
    QString name;
    QString version;
    QStringList dependences;
};

class medAbstractProcessPrivate;
class MEDCORE_EXPORT medAbstractProcess: public QObject, public QRunnable
{
    Q_OBJECT
public:
    medAbstractProcess(QObject *parent = NULL);
    virtual ~medAbstractProcess();

//    void addParameter(medAbstractParameter *parameter);
//    medAbstractParameter* parameter(QString name) const;
//    QList<medAbstractParameter*> parameters() const;

    virtual medProcessDetails details() const = 0;
public:
    virtual void cancel() = 0;

signals:
    void success();
    void failure();
    void progressed(float progression);
    void running(bool isRunning);

private:
    void _emitNotRunning();

private:
    medAbstractProcessPrivate* d;
};
```

It inherits from QObject and QRunnable so it can easily be run in a worker thread.

It emit signals to inform its current state, 
* success    -> emitted when the process has finished, if all went as expected.
* failure     -> emitted when the process has finished, if not success.
* progressed -> a float, between 0 and 100 representing the % of progression of the process.
* running    -> emmited each times the process is launch or have finished. 

It give access to a serie of details that provide information about the process. Those details are gathered in the medProcessDetails struct, there are read from the json files coming with abstractions and plugins.

It could be a good things to use subclass of `medAbstractParameter` to set the different parameters needed be concrete, it would allow us to retrieve them from there name even if there are not exposed in the abstractions (and give a way to modify them without GUI). It can also ease the serialization of process if we want to have it later. If we go that way we'll want to have the 3 commented methods to set/get them. Note that for now subclass of `medAbstractParameter` directly provide the GUI to modify theme. So for now if we want to have parameters used in process it means that the library where process are defined will have to link against ```Qt5::Widgets```

# medAbstractProcessPresenter

`medAbstractProcessPresenter` is an object holding a pointer on a medAbstractProcess instance, it provides some GUI components to drive this instance of medAbstractProcess. It has the responsibility of making the needed connections between the process and the GUI components.

It's defined in the medWidgets layer.

here is the header of `medAbstractProcessPresenter`

```c++
class medAbstractProcessPresenterPrivate;
class MEDWIDGETS_EXPORT medAbstractProcessPresenter: public QObject
{
    Q_OBJECT
public:
    medAbstractProcessPresenter(medAbstractProcess *parent = NULL);
    virtual ~medAbstractProcessPresenter();

    virtual medToolBox* toolbox() const = 0;
    virtual medViewContainerSplitter* viewContainerSplitter() const = 0;

protected:
    QPushButton* runButton() const;

protected slots:
    void runInThread();

private:
    medAbstractProcessPresenterPrivate* d;
};
```
The medAbstractProcessPresenter is parented by a medAbstractProcess. Setting the process used by the presenter can be done only from the constructor of  `medAbstractProcessPresenter`.  
There is no such things as `void setProcess(medAbstractProcess* process);` So one can't change the process a presenter is dealing with during all it's lifetime.

The methods to provide GUI components, such as `virtual medToolBox* toolbox() const = 0;`, construct a new instance of `QWidget`, make the needed connexions between the widget and the process, or/and the widget and the presenter (if an intermediate slot is needed) and finally return a pointer on the widget.

There is no members on any GUI components in the presenters, it can provide as many instances of GUI components as you need.

The protected method `QPushButton* runButton() const;` and the protected slot `void runInThread();` are here for the  purpose of factorisation: 
Every process have a run method, every presenter have to provide a GUI component to trigger this run. In that case it's a QPushButton which could be reused in `virtual medToolBox* toolbox() const = 0;`. The intermediate slot `void runInThread();` is used to run the process from the `QThreadPool`.

### UML diagram example

With a non abstract process `medPyramidalEstimateTransoProcess` which as a `setPatchSize` method non exposed by the abstractions.

[[process_presenter_uml1.png]]


# Plugins and factory

Concrete implementation of process can be dynamically loaded in plugins and access in the app via a factory as usal. Concrete implementation of presenters can also be dynamically loaded in plugins, either in the same plugin as the process it deal with, or in a separate plugin that need to link against the plugin where the process is defined.

The `medAbstractProcessPresenter* create()` method of the factories providing presenters do not take a QString as identifier in parameters, but a `medAbstractProcess*`. 
