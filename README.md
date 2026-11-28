# UiPath DemoApp

DemoApp is a UiPath Windows process that reads a PDF invoice, extracts the balance-related value from its text, and displays the result to the user.

## Use case 1: PDF test automation

The process is designed for a known invoice layout. It reads the invoice PDF, locates the text between `SubTotal:` and `Previous`, and presents that extracted value as the balance due.

The current workflow uses a fixed local input file:

```text
C:\Users\panka\Downloads\PankajSmart Invoice.pdf
```

Because this path is hard-coded in `Main.xaml`, the file must exist at that location on the machine where the process runs, or the workflow must be updated to use a different path.

## Workflow overview

The entry point is `Main.xaml`. The main processing sequence is organized as follows:

1. **Read the PDF**
   - `ReadPDFText` reads all text from the invoice PDF.
   - The extracted content is stored in the `extractedPdfContent` variable.
   - The full extracted text is written to the UiPath log.

2. **Extract the balance-related value**
   - `Extract Text` searches the extracted PDF text.
   - It starts after `SubTotal:` and ends before `Previous`.
   - The text between those markers is stored in the `result` variable.
   - The extracted value is also written to the UiPath log.

3. **Show the result**
   - A message box displays:
     `PDF content extracted successfully Balance Due is: <result>`

4. **Handle errors**
   - The processing is inside a `Try Catch Finally` block.
   - If an exception occurs, a message box displays a maintenance message.
   - The `Finally` block logs that it was executed.

## Workflow demonstration

The following image shows the UiPath workflow used for the PDF automation:

![UiPath PDF Automation workflow](UI-Path-PDF-Automation.jpg)

## Configuration

### Input PDF path

Update the `FileName` value of the `ReadPDFText` activity in `Main.xaml` when the invoice is stored somewhere else. The same path is represented in the activity's PDF resource configuration, so both related file references should remain consistent.

### Text markers

The extraction depends on these labels being present in the PDF text:

- Start marker: `SubTotal:`
- End marker: `Previous`

If the invoice template changes, update the `StartingText` and `EndingText` properties of the `Extract Text` activity. The current configuration extracts text between the two markers and does not perform numeric validation or currency conversion.

## Running the process

1. Open the `DemoApp` project in UiPath Studio.
2. Confirm that the configured PDF exists at the path used by `ReadPDFText`.
3. Run the `Main.xaml` entry point.
4. Review the UiPath log for the full PDF text and the extracted value.
5. Review the message box for the success or error result.

## Expected behavior

### Successful run

The process reads the invoice, logs its text, extracts the content between `SubTotal:` and `Previous`, logs the extracted value, and displays a success message containing that value.

### Error run

If reading the PDF or extracting its text fails, the catch branch displays:

```text
Sorry, Our systems is going through maintenance. Please try again later
```

The workflow then executes the `Finally` block and logs `Finally block executed`.

## Current limitations

- The PDF path is hard-coded and is not currently a workflow argument or configuration value.
- The extraction relies on the invoice containing the exact text markers `SubTotal:` and `Previous`.
- The workflow does not validate that the extracted value is a valid amount.
- The catch branch shows a generic maintenance message and does not log the exception details.
- The process is intended for the current invoice format and may need updated markers for other PDF templates.

## Project files

- `Main.xaml` — process entry point and PDF extraction workflow.
- `project.json` — project metadata and package dependencies.
- `README.md` — this use-case and setup documentation.


## Use case 2: browser automation

`DesktopAppAutomationDemo.xaml` automates a search workflow in Microsoft Edge using UiPath browser automation activities. It opens or attaches to a Google page, searches for `stemspark4kids-whiteboard`, submits the search, and opens the `StemSpark4kids Whiteboard App` result.

### Workflow demonstration

The following image shows the browser automation workflow:

![Desktop app browser automation demonstration](DesktopAppAutomationDemo.jpg)

### Steps performed

1. **Open or attach to Microsoft Edge**
   - The `Use Browser Edge: Google` application card targets Microsoft Edge.
   - The browser scope is configured for a Google page.
   - The application card attaches by browser instance and uses the configured Google URL and page selectors.

2. **Enter the search text**
   - `Type Into 'TEXTAREA ti6dpd'` targets the Google search text area.
   - The workflow types:
     ```text
     stemspark4kids-whiteboard
     ```
   - The activity activates the browser and types into the search field.

3. **Submit the Google search**
   - `Keyboard Shortcuts` sends the Enter key to submit the search.
   - The shortcut uses the configured hardware-events interaction mode.

4. **Open the expected result**
   - `Click 'StemSpark4kids Whiteboa…'` targets the Google search result heading.
   - The workflow clicks the result named `StemSpark4kids Whiteboard App`.
   - The click is performed on the Google search results page.

5. **Complete the browser sequence**
   - After the result is clicked, the browser automation sequence ends.
   - The workflow does not currently extract page content, validate the destination page, or perform additional actions after opening the result.

### Browser automation prerequisites

- Microsoft Edge must be installed and available on the execution machine.
- The machine must have network access to Google and the target search result.
- The Google page structure and result text must remain compatible with the configured selectors.
- The target result must be available under the name `StemSpark4kids Whiteboard App`.

### Browser automation limitations

- The search term is hard-coded as `stemspark4kids-whiteboard`.
- The workflow depends on Google and Microsoft Edge being available.
- The result click depends on the visible result text and the captured Google selectors.
- No post-click validation is configured.

## Prerequisites

- UiPath Studio compatible with the project version.
- A Windows-compatible UiPath process project.
- The following project dependencies:
  - `UiPath.PDF.Activities` version `4.7.0`
  - `UiPath.System.Activities` version `26.10.1`
  - `UiPath.IntegrationService.Activities` version `1.36.0` is listed in `project.json`; the current PDF extraction path uses the PDF activity package directly.
- Access to the input PDF at the configured local path.


