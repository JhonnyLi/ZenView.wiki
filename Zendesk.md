# Zendesk
Implementation documentation.

1. OAuth2 authentication
2. Api







## Api integration
    {"message": {
	   "ticket": {
		"ticket_id" : "{{ticket.id}}",
		"status" : "{{ticket.status}}",
		"priority" : "{{ticket.priority}}",
		"title": "{{ticket.title}}",
		"description": "{{ticket.description}}"
	   },
	   "requester" : {
		"requester_field" : "{{ticket.requester_field}}",
		"full_name": "{{ticket.requester.name}}",
		"email" : "{{ticket.requester.email}}",
		"organization" : {
			"name" : "{{ticket.organization.name}}"
		}
	   },
	   "assignee" : {
		"name" : "{{ticket.assignee.name}}",
		"email" : "{{ticket.assignee.email}}"
	   }	
	}
    }
