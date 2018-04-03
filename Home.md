<div>
// Read embed application token from textbox
var txtAccessToken = $('#txtAccessToken').val();
 
// Read embed URL from textbox
var txtEmbedUrl = $('#txtReportEmbed').val();
 
// Read report Id from textbox
var txtReportId = $('#txtEmbedReportId').val();
 
// Read page name from textbox
var txtPageName = $('#txtPageName').val();
 
// Read visual name from textbox
var txtVisualName = $('#txtVisualName').val();
 
// Read embed type from radio
var tokenType = $('input:radio[name=tokenType]:checked').val();
 
// Get models. models contains enums that can be used.
var models = window['powerbi-client'].models;
 
// Embed configuration used to describe the what and how to embed.
// This object is used when calling powerbi.embed.
// This also includes settings and options such as filters.
// You can find more information at https://github.com/Microsoft/PowerBI-JavaScript/wiki/Embed-Configuration-Details.
var config= {
    type: 'visual',
    tokenType: tokenType == '0' ? models.TokenType.Aad : models.TokenType.Embed,
    accessToken: txtAccessToken,
    embedUrl: txtEmbedUrl,
    id: txtReportId,
    pageName: txtPageName,
    visualName: txtVisualName
};
 
// Get a reference to the embedded report HTML element
var embedContainer = $('#visualContainer')[0];
 
// Embed the report and display it within the div container.
var report = powerbi.embed(embedContainer, config);
 
// Report.off removes a given event handler if it exists.
report.off("loaded");
 
// Report.on will add an event handler which prints to Log window.
report.on("loaded", function() {
    Log.logText("Loaded");
});
 
report.on("error", function(event) {
    Log.log(event.detail);
 
    report.off("error");
});
Log
 Copy    Clear

Embedded view
</div>