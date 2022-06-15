# Landing Page
* At the top of the page, there will be two links:
   * "Search for sources of law and policy to view or edit" - a link to jump down to the Country field in the search
   * "Create new law or policy source if it does not already exist" - a link to go to the Create Law or Policy Source page
* These two top links will not appear if the user is not logged in. Instead the text "Search for sources of law and policy to view" will appear.

* Initially the search results area will be empty until the user performs a search. The search results area will say "Search results will appear here".

**Search behaviour**
* User can select a country, province / territory, and law or policy name keywords to search
* Searching "All countries" without any search terms will return all sources of law and policy.
* "Province / territory" selector is disabled until a named country is selected
* Selecting "All countries" from the Country selector does not enable "Province / territory" selector
* When the Province selector is disabled, the default text will read "Select a country first"

**Search results and paging behaviour**
* If search yields results, a search summary string will precede the search results.
    * Template: "Found [total number of results] items for [Local], [Prov], [Country] with keywords: "[keywords]". Showing results [start] to [end]."
    * Example: "Found 42 items for Mississauga, Ontario, Canada with keywords: "foobar". /n Showing results 1 to 10."
* Search results are paged 10 items at a time using "Previous 10 items" and "Next 10 items" links.
* Search results are grouped according to Country, Federal law and policy sources (if present), Province (if present), and Municipality (if present).
* Previous and next navigation is removed / hidden if there are no previous or next page of items.
* Prev / Next links do not appear if search results are 10 items or less
* Name of the law/policy will be a link to view the law or policy.
* Details of the Law or Policy will appear in the following order:
    * "Jurisdiction"
    * "Year in Effect"
    * "Type"
    * "Number of provisions"
    * Note: this order should mirror the same order as when viewing a single law / policy

<img src="https://user-images.githubusercontent.com/564762/164307383-5e9eee27-60f1-401e-8a12-43f1fe306f8c.png" width="50%" height="50%">

Above: default view - not logged in.

<img src="https://user-images.githubusercontent.com/564762/163418682-3b640b4f-bf52-48cf-8b94-c7d1de71a98c.png" width="50%" height="50%">

Above: default view - logged in.

<img src="https://user-images.githubusercontent.com/564762/173828245-498bbfff-dd08-4db2-8ca2-2158783a08f6.png" width="50%" height="50%">

Above: view with search results.

# View Law or Policy Source

* User can view a single Law or Policy by selecting the name of the law or policy from a list of search results.
* Page title will be the name of the Law or Policy source
* Details of the Law or Policy will appear in the following order:
   * "Jurisdiction"
   * "Year in Effect"
   * "Type"
   * "Effect on Legal Capacity"
   * Note: this order should mirror the order as seen in the Law and Policy Sources search results
* If user is logged in, "Edit [L/P Name]", "Add Provisions", and "Edit" (provisions) links are visible. These links are not present if not logged in.
* Under the "Provisions" header, all the details of the provisions will be visible:
   * Section / subsection value
   * Provision text
   * Link to the reference (suggested labelling "Section / Subsection {Section-subsection value} Reference")
   * Under "Other Information" header:
       * `["Status", "Outcome", "Cognitive", "Decision-making capability", "Status/Outcome", "Status/Cognitive", "Outcome/Cognitive"] approach to legal capacity`.
           * No text shown if value is `Not Applicable`.
       * `Recognizes ["Independent Only", "Interdependent Only", "Independent and Interdependent"] decision making capability`.
Approach to Legal Capacity
           * No text shown if value is `Not applicable`
   * Under the "Legal Information" header:
       * `[This provision is, or has been, subject to a constitutional or other court challenge.] / [This provision is the result of a court challenge.]`
           * If this value is "Not applicable", then the "Legal Information" section (everything below the "Legal information" header) is not shown.
       * `Type of Decision:  ["Personal Life and Care", "Health Care", "Financial and Property"]`
           * This is not shown if none of these values are present.
       * Decision Citation is omitted if there is no value.

<img src="https://user-images.githubusercontent.com/564762/166256508-544894c9-d696-4e3a-92e2-dcfe4fa5ad8e.png" width="50%" height="50%">

# Create Law or Policy Source

From the Law and Policy Sources page, the user can follow the link to create a new law or policy source.
* The order of the editable fields on the form mirror the same order the information appears on other pages

* `Text field` - "Law or Policy Name (required)"
    * **Note** Mockup label is outdated. It should say "Law or Policy Name (required)".
* `Select` - "Country (required)"
    * An empty option is available at the top of the list of available provinces and territories.
    * If the empty option is selected, the following happens to Province/Territory:
        * any value is cleared and default value "Select a country first" appears
        * Province/Territory selector is disabled
* `Select` - "Province / Territory"
    * Conditionally enabled when country is selected
    * When the Province selector is disabled, the default text will read "Select a country first"
    * This is similar behaviour to the Province / Territory selector in the Search function.
    * An empty option is available at the top of the list of available provinces and territories.
    * If the empty option is selected, the following happens to the Municipality field:
        * any value is cleared
        * field is disabled
        * default text will read "Choose a province or territory first"
* `Text field` - "Municipality"
    * Text field is disabled until a province or territory is selected.
    * While Province has not been selected, the default text will read "Choose a province or territory first"
* `Text field` - "Year in Effect (required)"
    * Integer values from 1830 to current year
* `Text field` - "Reference / Link"
    * With helper text "Web link or URL. Example: https://www.example.com"
* `Select` - "Type"
    * Values:
        * "Statute"
        * "Policy"
        * "Constitutional"
        * "Case Law"
        * "Regulation"
        * "Quasi-Regulational"
        * "Not specified"
* `Radio group` - "Effect on Legal Capacity"
    * Values:
        * "Core - directly affects legal capacity"
        * "Supplemental - indirectly affects legal capacity"

<img src="https://user-images.githubusercontent.com/564762/163858526-55eca10d-200b-4aff-b770-7625836209e7.png" width="50%" height="50%">

## Edit Law or Policy Source

When editing an existing Law or Policy source, it will appear and behave like creating a new law or policy source (see above) with the addition of the Delete button.

* Descriptive text - "Delete this Law or Policy source"
* `button` - "Delete"
* Helper text - "You will be asked to confirm this action"

<img src="https://user-images.githubusercontent.com/564762/163859049-f8b5b739-039e-4ead-a54a-b8ef2f8f528f.png" width="50%" height="50%">

# Validation and Error Handling
* Check for required fields:
    * Law or Policy Name - error message "Law or Policy Name is required"
    * Country - error message "Country is required"
    * Year in Effect - error message "Year in Effect is required"
* "Year in effect"
    * Validation - should have an integer value between 1830 to current year.
    * Error message "Year in Effect should have a value between 1830 and 2022".
* "Reference / Link"
    * Validation
        * Reference URL should be wellformed
        * If URL is missing `https://`, it will be added.
    * Error message - "Enter a valid URL or link."
* If validation and submission is successful, then the page redirects to viewing the Law or Policy that was just created.

See "[Form Validation and Error Messages](https://github.com/fluid-project/lcil/wiki/v0.1-Functional-Spec#form-validation-and-error-messages)" for mockup.

## Delete Law or Policy Source

When the user chooses to delete a Law or Policy source, a dialog will appear to confirm the action.

* Dialog header - "Confirm deletion" 
* Summary of item being deleted: Name, Jurisdiction, Year in Effect.
    * Note - summary can be generated from the required fields when creating Law or Policy
* Confirmation question - "Are you sure you want to delete this Law or Policy source?"
* `Button` - "No, cancel"
* `Button` - "Yes, delete it"
* `Button` - "Close" (X in corner)

To discuss:
* UIO remains accessible while dialog is presented.

![image](https://user-images.githubusercontent.com/564762/163859778-5ea21ec9-9544-4571-b329-04c865a2eb53.png)

# Archive Law or Policy Source

Todo

The purpose of this function is to put a law and policy source in a state which will not allow any further edits and de-list it from searching. This is useful for situations where a law and policy source is old (i.e. it's been replaced by an updated policy and should be deleted), but is still referenced by regime assessments.