# Database structure (Google Sheets)

The whole system uses one Google Sheet ("YouTube Automation Database") with 7 tabs. Each CSV in this folder is the header row of one tab: create a sheet, add tabs with these exact names, and paste each header row (or import the CSV).

Every workflow links rows across tabs with the **Video ID** column.

## Video Ideas

`Video ID` | `Topic` | `Title` | `Category` | `Status` | `Priority` | `Date Added` | `Explanation` | `Target Audience`

## Content Research

`Video ID` | `Video Topic` | `Video Title` | `Learning Objective` | `Main Points` | `Viewer Questions` | `Introduction` | `Main Content` | `Examples` | `Conclusion` | `Information to Verify` | `Research Generated At`

## Scripts

`Video ID` | `Video Topic` | `Video Title` | `Opening Hook` | `Introduction` | `Script Sections` | `Conclusion` | `Call To Action` | `Full Script` | `Fact Check Notes` | `Research Source` | `Script Generated At`

## Content Calendar

`Video ID` | `Video Title` | `Publish Date` | `Status` | `Notes` | `Video Topic` | `Title Option 1` | `Title Option 2` | `Title Option 3` | `Title Option 4` | `Title Option 5` | `Recommended Title` | `YouTube Description` | `Keywords / Tags` | `Video Summary` | `Chapters / Sections` | `Publishing Data Generated At` | `Thumbnail Concept` | `Thumbnail Text` | `Thumbnail Visual Description` | `Thumbnail Image Prompt` | `Thumbnail Design Notes` | `Thumbnail URL` | `Thumbnail Status` | `Thumbnail Brief Generated At` | `Title` | `Script Status` | `Video Status` | `Reminder Sent`

## Video Performance

`Video ID` | `Video Title` | `Topic` | `Publish Date` | `Views` | `Likes` | `Comments` | `Watch Time (Hours)` | `CTR (%)` | `Impressions` | `Subscribers Gained` | `Status` | `Data Type`

## Analytics Reports

`Report ID` | `Report Date` | `Data Type` | `Videos Analyzed` | `Total Views` | `Total Likes` | `Total Comments` | `Total Watch Time (Hours)` | `Average Engagement Rate (%)` | `Average CTR (%)` | `Average View Duration (Minutes)` | `Topic Metrics JSON` | `Video Metrics JSON` | `AI Insights` | `Simulation Disclaimer`

## Error Log

`Error ID` | `Failed At` | `Workflow Name` | `Workflow ID` | `Failed Node` | `Error Message` | `Execution ID` | `Execution URL` | `Run Mode` | `Status`
