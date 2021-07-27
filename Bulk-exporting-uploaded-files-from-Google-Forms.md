You can use [Google Script](http://script.google.com) to grab all uploads made using the [adults social care Google form](https://docs.google.com/spreadsheets/u/2/d/1ILFe7c9reWSVnoz9o94qpB2hd7bOFe5Qx4T_x2iJXqo/edit?resourcekey&usp=forms_web_b#gid=442208276), process them and bulk-upload them to our native platform.

As a bonus, we can also grab google-generated preview images, where they exist, saving us from generating them ourselves.

See Google's reference for the [Sheets](https://developers.google.com/apps-script/reference/spreadsheet?hl=en) and [Drive](https://developers.google.com/apps-script/reference/drive?hl=en) services for more ideas.

```js
const SHEET_ID = 'ADD_GOOGLE_FORM_RESPONSE_SHEET_ID_HERE'

const start = () => {
  const sheet = SpreadsheetApp.openById(SHEET_ID)
  const rows = sheet
    .getDataRange()
    .getDisplayValues()

  const rawUploads = transformData(rows)

  const readyUploads = rawUploads.map((upload) => {
    const fileId = upload.url.split("?id=")[1]
    const file = DriveApp.getFileById(fileId)
    return{
      ...upload,
      blob: file.getBlob(),
      previewImageBlob: file.getThumbnail(),
      type: file.getMimeType(),
    }
  })

  // TODO: for each upload, actually send it to the hackney documents api
  // console.log(readyUploads)
}

const transformData = (rows) => [].concat.apply([], rows.map((row, i) => {
    // ignore first (header) row
    if(i === 0) return false

    // common metadata for each file
    const metadata = {
      uploadedAt: new Date(row[0]),
      uploadedByEmail: row[47],
      socialCareId: parseInt(row[45] || row[48]),
    }

    const files = []

    // 1.
    files.push({
      ...metadata,
      title: row[21],
      url: row[23]
    })

    // 2.
    if(row[28])
      files.push({
      ...metadata,
      title: row[26],
      url: row[28]
    })

    // 3.
    if(row[33])
      files.push({
      ...metadata,
      title: row[31],
      url: row[33]
    })

    // 4.
    if(row[38])
      files.push({
      ...metadata,
      title: row[36],
      url: row[38]
    })

    // 5.
    if(row[43])
      files.push({
      ...metadata,
      title: row[41],
      url: row[43]
    })

    return files
  }).filter(Boolean))
```