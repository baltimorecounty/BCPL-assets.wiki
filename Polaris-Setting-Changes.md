The following setting changes were made in Polaris for the 2018 web redeisgn deployment. They are included here for reference in future Polaris upgrades in the case of a regression.

**Administration > Explorer > System > System: BCPL > Profiles > PAC > Enriched Data**
- Tab: Syndetics
  - Change the *http* in the "URL prefix" field to *https*.

**Administration > Explorer > System > System: BCPL > Profiles > PowerPAC > Title Display: Configure**
- Configuration: Brief (Monograph)
  - In zone 2, change "snippet" to "summary"
- Configuration: Brief (serial)
  - In zone 2, change "snippet" to "summary"
- Configuration: Brief (Monograph)
  - In zone 5, remove "Local Availability"
	
**Administration > Explorer > System > System: BCPL > Profiles > PowerPAC > Portal custom content (url)**
- Clear out value

**Administration > Explorer > System > System: BCPL > Profiles > PAC > Search setting defaults**
- Change sort from "Relevance" to "Most Popular" for the local database search in the following tabs: Quick, Keyword, Browse, Phrase, Exact, Advanced, Boolean
	 
**Administration > Explorer > System > System: BCPL > Profiles > PowerPAC > Dashboards: Narrow your search & related searches**
- Tab: Narrow Your Search
  - Uncheck "Show initially expanded" on the following dashboard elements:
    - Subjects
    - Authors
    - Series
    - Publication Date
    - Popularity
    - Target Audience
    - Language
    - Literary Form

- Tab: Related Searches
  - Uncheck "Show initially expanded" on the following dashboard elements:
    - Other Searches
    - Subjects
    - Authors
    - Other Databases
    - Series			

**Administration > Explorer > System > System: BCPL > Profiles > PAC > Patron Access Options**

- Tab: Contact Info
    - Check the box for "Almost overdue/Auto-renew" (near the bottom)

**Administration > System > Server > ILS-TEST > Parameters:**

- URL of the Mobile PAC's root; change use HTTPS instead of HTTP
- URL of the PowerPAC's root; change use HTTPS instead of HTTP	