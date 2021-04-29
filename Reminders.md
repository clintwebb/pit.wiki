# Reminders

It would be nice for the system to be able to send reminders out to people when certificates (or other items) are due to expire.

> But how would the system be able to do that if it cannot see any of the actual data in an organisation?

Since we can't rely on the chance that Users will login to the system, which could trigger a reminder, so we actually need to prepare all that from when we actually do know about it... and that is when the certificate (or other item) is entered into the system.

When people setup an Organisation, a default reminder template will be created, which users can the modify.  But reminders and any other groupings can actually be done at Group levels.

## Example

Let say we have a certificate: www.abc123.com
We received that from another business whose services we use.  
We add it to our Organisation... under a Group called "Business Partners".
Inside that group, we have a Reminder template so that it used wording we liked.  Note that the template is generic, not specific to this certificate, but is specific to that Group

    SUBJECT: IMPORTANT - Certificate Reminder: {CERTNAME}
    Admins, Certificate {CERTNAME} is expiring by {CERTEXPIRY}.
    Check this link for details.
    {CERTFULLURL}

When the new certificate is 'uploaded', the contents are extracted and presented to the user.  Since it is a certificate we are storing, it will give the User some options on what to do with it.  Including setting a reminder.

The reminder could be set for... say 60 days.  And actually, multiple reminders could be in-place..  90 days, 60 days, 30 days, 15 days...

The User can also include some instructions on who to contact to obtain a new certificate and arrange for testing, or installation... or it could be just a link so some other internal documentation system within the company.

When the certificate is saved, a Reminder packet is then generated.  It is a slight risk, in that the contact details of who to send the reminder to will be potentially exposed, so we would recommend that the reminders are sent to a generic email address (like support@company.com).  People may also decide not to actually include links in the email.

> So what stops the reminder emails?

Well, there are several situations that would trigger the pending reminders to be purged.
They are:
* if the certificate is deleted.
* if the certificate is marked as 'disabled' (note, a disabled certificate doesn't really change it in the system, it just allows users the ability to indicate that they no longer need it.
* a new certificate is uploaded or added to the Entry, the existing reminders will be purged, and new Reminders will be established.
* a user marks the certificate as 'resolved'.  This can be done even without uploading a new certificate.


On a side note, when looking in a Group, the Certificate Entries in that group will be shown as Active, Expiring, Expired, Disabled or Resolved.  This is for the User's benefit and doesn't really affect the system.

