I'm not sure how soon I'll be able to get to implementing these features, but this is what I have planned:

- [x] **Data Views with DataTables** - Fully functional datatables (sort, search, pagination), modals for editing/adding/deleting. Use Angular for async loading of data. Use ASP for dynamic fields presentation. Use toastr notifications for confirmation and error messages.
- [ ] **Configurable Recursive Navigation** - The navigation sidebar would be fully configurable, including hierarchical links. Each link would either point to one of the data views, or to a custom URL. If a link points to a dataview, it would automatically be visibly set as "active" when its dataview is opened. A navigation link could be activated by more than one dataview (in case there are dataviews that link to each other, and/or if there's a hierarchy between them).
- [ ] **Data View Action Links** - Each dataview can have, in addition to its data displayed, also a set of customizable "action buttons". Each such an action button can either be one of the following:
  - Regular HTTP link
  - Custom database T-SQL command
  - Parameterized database T-SQL command (will use a modal dialog to set parameter values before execution, and/or use pre-configured default values)
- [ ] **Data Charts** - Using the free javascript chart libraries (chart.js, morris.js, Flot, inline charts), I want to make it possible to present configurable chart data, instead of or in addition to the regular datatables. This is NOT going to be easy to implement, I fear the day when I'll reach this... But it's such a cool idea I just won't forgive myself for not doing it.

The AdminLTE 2.4.5 web template has a lot of very cool features. It'll be interesting to see how many of them I can implement dynamically, and how well it would eventually work.