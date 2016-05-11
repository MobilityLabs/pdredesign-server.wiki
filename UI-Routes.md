# UI Routes

Use this snippet to generate information on new routes.  Place it at the top of the `HomeCtrl`.

    console.log(angular.toJson($state.get().sort(function(a, b) {
      return a['url'].localeCompare(b['url'])
    })));

## Unscoped routes

### `/`
 - Needs authentication: false

### `/administrators`
 - Needs authentication: false

### `/educators`
 - Needs authentication: false

### `/faqs?role&topic`
 - Needs authentication: false

### `/grant/:token`
 - Needs authentication: true

### `/home`
 - Needs authentication: true

### `/invitations/:token`
 - Needs authentication: false

### `/login`
 - Needs authentication: false

### `/login{redirect:.*}`
 - Needs authentication: false

### `/logout`
- Needs authentication: false

### `/networks`
 - Needs authentication: false
 - Is network partner: true

### `/partners`
- Needs authentication: false

### `/privacy`
- Needs authentication: false

### `/reset`
 - Needs authentication: false

### `/reset/:token`
 - Needs authentication: false

### `/settings`
 - Needs authentication: true

### `/signup`
 - Needs authentication: false

### `/terms-of-use`
 - Needs authentication: false

## About pages

### `/about/pdredesign`
 - Needs authentication: false

### `/about/ra/assessment`
 - Needs authentication: false

### `/about/dt/inventory`
 - Needs authentication: false

### `/about/dt/analysis`
 - Needs authentication: false

## Assessments

### `/assessments`
 - Needs authentication: true

### `/assessments/:assessment_id/consensus`
 - Needs authentication: true

### `/assessments/:assessment_id/consensus/:response_id`
 - Needs authentication: true

### `/assessments/:asssessment_id/responses`
 - Needs authentication: true

### `/assessments/:assessment_id/responses/:response_id`
 - Needs authentication: true

### `/assessments/:id/assign`
 - Needs authentication: true

### `/assessments/:id/dashboard`
 - Needs authentication: true

### `/assessments/:id/report`
 - Needs authentication: true

### `/assessments/shared/:token/report`
 - Needs authentication: false
 

## Inventories

### `/inventories`
 - Needs authentication: true

### `/inventories/:id/assign`
 - Needs authentication: true
 
### `/inventories/:id/edit`
 - Needs authentication: true

### `/inventories/:id/report`
 - Needs authentication: true

### `/inventories/shared/:inventory_share_token/report`
 - Needs authentication: false


## Analyses

### `/analyses`
 - Needs authentication: true

### `/inventories/:inventory_id/analyses/:analysis_id/analysis_consensus`
 - Needs authentication: true

### `/inventories/:inventory_id/analyses/:analysis_id/consensus/:response_id`
 - Needs authentication: true

### `/inventories/:inventory_id/analyses/:analysis_id/analysis_responses`
 - Needs authentication: true

### `/inventories/:inventory_id/analyses/:analysis_id/analysis_responses/:response_id`
 - Needs authentication: true

### `/inventories/:inventory_id/analyses/:analysis_id/assign`
 - Needs authentication: true
 - State: `analysis_assign`

### `/inventories/:inventory_id/analyses/:analysis_id/dashboard`
 - Needs authentication: true
 - State: `analysis_dashboard`

### `/inventories/:inventory_id/analyses/:analysis_id/report`
 - Needs authentication: true

### `/inventories/:inventory_id/analyses/shared/:analysis_share_token/report`
 - Needs authentication: false
 