The purpose of this project is to provide the most versatile and robust implementation of *ICommand* interface in .NET.

You will find here various examples of using the command, ranging from the simplest scenarios inside view models and to the most complex ones which involve visual tree analysis. Sit back and enjoy the ride!

# Supported platforms

***


The package contains two parts: **Core** which is a PCL with Profile 111 and **Platform** which contains platform-specific assemblies. The supported platforms include: .NET, Windows 8.1, Windows Phone 8.1 and UWP.

# Basic usage

***

The most basic usage involves two main actors: **View** and **ViewModel**

**ViewModel**

    private ICommand _testCommand;
    public ICommand TestCommand 
    {
        get 
        {
              return _testCommand ?? (_testCommand = ActionCommand.Do(SomeInternalHandling)); 
        }
    }

**View**

    <Button Command="{Binding TestCommand}" />

In this simplistic scenario we see clean separation between view and its view-model, lazy initialization of the command and small portion of **ActionCommand** API. More to come!

# Conditions

***

Lots of times you would want the presentation element to change its visual state according to a certain predicate. The easiest way to achieve this would be via **When** function:
 
     var command = ActionCommand.When(CanExecute).Do(SomeMeaningfulWork);

     void bool CanExecute()
     {  
       //always on
       return true;
     }

     void SomeMeaningfulWork()
     {
       //just chillin'
       return;
     }