sender authentication:

single sender verification

create apikey
full access
api key copy
in vscode sendgrid apikey plakken
create template
om namen mee te geven bv namen van de gebruiker {{name}} gebruiken dit zijn de variabelen van onze vscode
 voor een button (link) moeten we ook de link meegeven {{link}}
na opslagen krijg je template id copy en paste in .env van vs code


helper.ts (is nog wel aangepast)
```ts
sendverficationEmail in de try{
const msg = { from: FROM_EMAIL as string, template_id: data.type === "verify" ? SENDGRID_TEMPLATE_ID_VERIFY : SENDGRID_TEMPLATE_ID_RESET, personalizations: [ { to: [ { email: data.email, }, ], dynamic_template_data: { ...data, date: new Date().toLocaleDateString("nl-BE"), }, }, ], content: [ { type: "text/html", value: "<p>This is a placeholder content.</p>", }, ] as [MailContent], }; JSON.stringify(msg.personalizations); await sgMail.send(msg);
}
```