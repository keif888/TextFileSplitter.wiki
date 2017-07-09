# How To Use

There are a few steps that need to be done to utilise this component.

1. Drag the component into a Data Flow as a Source
1. Open the component
1. [[Add a Connection Manager|Adding a connection manager]]
    1. The connection manager should be setup with a least two columns.
    1. The Type Column, which has the data field that determines what is on a row
    1. The Data Column, which has the rest of the row in it (as a single field)
    1. You can preview the data, which takes a bit longer than you expect as it's generating and compiling a C# class behind the scenes.
1. [[Define the usage|Defining column usage on Pass Through tab]] of the defined columns from the connection manager
    1. You must have a RowType (which corresponds to the Type Column)
    1. You must have a RowData (which corresponds to the Data Column)
    1. You can preview the data, which takes a bit longer than you expect as it's generating and compiling a C# class behind the scenes.
1. [[Define the outputs|Populate the Output tab]]
    1. First you must set the Selector Value for the 1st record that is seen.
    1. Then if you are using a delimiter of comma, tab, semicolon or tilde, you can use the Generate Outputs button, and it will attempt to add your outputs and their columns.  For other delimiters it will add outputs and may add the output columns.
    1. Now you should rename the generated output columns and if desired the output names themselves
    1. You can also set all the types of the output columns, and whether the column is optional, or to be nulled on error.
        1. For optional columns, all columns after the optional column are optional and should be so set.
        1. An error message will be shown if this is not the case...


And that is it.
You now have a source component with multiple outputs.


