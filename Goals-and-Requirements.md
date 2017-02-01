# Petreon Core Goal

* Provide a service to allow an NPO to run donation campaigns for individual
  rescuees

## Two sets of features to achieve this goal

* NPO management of available rescuees and their donations campaigns
  
    0.  NPO can manage its own info
        - Manage general info (contact information, description, ...)
        - Manage money related info (bank accounts, Paypal accounts, ...)
    0.  NPO can manage their list of rescuees (add, remove, update)
    0.  NPO can mark rescuees as adopted
    0.  NPO manage (create, remove, update) donation campaigns, which could be
    associate with a specific rescuee or not
        - Example:
            - food donation campaign to maintain current rescuees
            - donation campaign to cover spaying/neutering for a new rescuee
    0.  NPO can batch create new campaigns - stretch goal
        - Example: create food donation campaigns for every rescuee in the
          shelter

* Users (donors)

    0. Donors should be able to browse for current rescuees for adoption
    0. Donors should be able to browse for current campaigns
    0. Donors should be able to donate for a campaign (\*)
    0. Donors should be able to share rescuees and campaigns on social media
    (\*)

## Todo

- Define payment methods we should deliver first, if at all
    - First, if available, the NPO would fill in their bank account info
    - Then we should offer to integrate with other services, like Paypal
        - *Maybe* this is not a priority for v1.0

- Define which social media integrations we should add for v1.0
    - Maybe simply pick something like those Wordpress plugins with several
      options built-in (if possible at all?)
