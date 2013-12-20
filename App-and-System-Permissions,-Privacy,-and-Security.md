The following discusses **anticipated** features for the WinStore release.

### Summary of Standard WinStore App Permissions
  * Cost: free
  * Category: Health & Fitness (no given category is ideal)
  * In-app paid services: none
  * Uses Azure cloud: no
  * Markets: worldwide, except countries under US sanctions
  * Age rating: 12+ (the recommended choice when age is not important, and the app needs webcam access.)
  * Cryptography: Yes, with ECCN number EAR99 (discussed below)
  * Release date: once passed certification

### Cryptography and ECCN
The first release uses encryption for local caching of TriageTrak user name and password.  It is anticipated that further versions may offer additional levels of encryption, depending on hospital feedback.  For that reason, a US Export Commodity Control Number (ECCN) is specified.  The Microsoft Store requires that applications that use encryption beyond password and DRM protection have an ECCN; see

[[http://msdn.microsoft.com/en-us/library/windows/apps/hh694069.aspx]]

(This might also be the case with other app stores or on-line distribution methods.)

The ECCN number can be self-assigned.  See the brochure available from:

[[http://www.bis.doc.gov/index.php/licensing/commerce-control-list-classification/export-control-classification-number-eccn]]

Of particular note is this guidance from [[http://www.bis.doc.gov/index.php/policy-guidance/encryption/identifying-encryption-items]]:

_"Is this hardware or software specially designed for medical end use?_

_The Nota Bene to Note 1 of Category 5, Part 2 provides:_

_N.B. to Note 1: Commodities and software specially designed for medical end-use that incorporate an item in Category 5, part 2 are not classified in any ECCN in Category 5, part 2._

_Items that are specially designed for medical end use are not controlled under Category 5, Part 2 of the CCL.  Items specially designed for medical end use are EAR99.  There is a Statement of Understanding for medical equipment in Supplement No. 3 to Part 774 of the EAR."_

More recent changes discussed in Note 4 regarding use of encryption for medical record confidentiality reinforce that this is not controlled under Category 5, Part 2.  See also:

[[http://beta-www.bis.doc.gov/index.php/policy-guidance/encryption/encryption-faqs]]

In plain English, this doesn't say that no ECCN is needed.  Instead, the appropriate ECCN is the "basket" category EAR99, for which no export license is required (abbreviate NLR) for *most* destinations or recipients.

Countries with US sanctions (currently Cuba, Iran, Syria, North Korea, North Sudan) can often receive medical technology if licensed on a case-by-case basis, under sanction-waiver provisions.  But these countries aren't enumerated as market options in the Microsoft Store.  Note that since TriagePic source code is without-charge and open-source, this limitation chiefly affects its distribution through the Windows Store mechanism, and distribution of TriageTrak.