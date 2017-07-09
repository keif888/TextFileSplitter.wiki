** Incomplete **
When you first open the Outputs tab, the default settings are in place.

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_OutputsTab1.png|alt=Initial View of the Outputs tab]]

You will probably want to rename the Output Name to something reasonable, and also rename the Key column.

You **MUST** set the Selector Value which indicates a record is a Key value. (001 in this case)

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_OutputsTab2.png|alt=Partially configure key output]]

On this tab there is a Type drop down, which is shown with KeyRecords in it.

The following are available options:

1. KeyRecords
    1. This indicates that it stores key values for use elsewhere.  One of these **MUST** exist.
    1. Will have a key column to hold the GUID of this KeyRecord.
    1. Don't rename the key column, as it throws an error.
1. DataRecords
    1. Data on this output will be processed normally.
    1. Will have a column to hold the GUID of the associated KeyRecord.
1. MasterRecord
    1. This indicates that this output will have children associated with it.
    1. Data on this output will be processed normally.
    1. Will have an extra column to hold the GUID of this master record.
    1. Will have a column to hold the GUID of the associated KeyRecord.
1. ChildMasterRecord
    1. This indicates that this output will have children associated with it.
    1. This indicates that this output has a master associated with it.
    1. Will have an extra column to hold the GUID of the associated master record.
    1. Will have an extra column to hold the GUID of this master record.
    1. Data on this output will be processed normally.
1. ChildRecord
    1. This indicates that this output has a master associated with it.
    1. Data on this output will be processed normally.
    1. Will have an extra column to hold the GUID of the associated master record.
    1. Will have a column to hold the GUID of the associated KeyRecord.

You can now hit the Generate Outputs button.  This will derive Outputs and Columns (which work for Comma, Tilde, Tab and Semicolon as delimiters.  Others may function, but no guarantees.).

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_OutputsTab3.png|alt=Output tab after Generate Outputs]]

After the generation of outputs and columns, you should assign the types to the outputs and the data types to the columns.

[[https://github.com/keif888/TextFileSplitter/blob/master/DocoImages/TFS_OutputsTab4.png|alt=Output tab with KeyRecords completed]]

This shows a Master record being configured.




