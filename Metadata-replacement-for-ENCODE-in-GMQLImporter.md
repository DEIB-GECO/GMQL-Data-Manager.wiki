This is an example of metadata replacement, extract from the one used for ENCODE. This file is referred from the main configuration XML to replace by using regular expressions metadata field names in the transformation process:

<metadata_replace_list>

    <metadata_replace>

        <regex>^file\|accession$</regex>

        <replace>File accession</replace>

    </metadata_replace>

    <metadata_replace>

        <regex>^accession$</regex>

        <replace>Experiment accession</replace>

    </metadata_replace>

    <metadata_replace>

        <regex>^file\|file_type$</regex>

        <replace>File format</replace>

    </metadata_replace>

    <metadata_replace>

        <regex>^file\|output_type$</regex>

        <replace>Output type</replace>

    </metadata_replace>

    <metadata_replace>

        <regex>^assay_title$</regex>

        <replace>Assay</replace>

    </metadata_replace>

    <metadata_replace>

        <regex>^biosample_term_id$</regex>

        <replace>Biosample term id</replace>

    </metadata_replace>

    <metadata_replace>

        <regex>^biosample_term_name$</regex>

        <replace>Biosample term name</replace>

    </metadata_replace> 

</metadata_replace_list>