# Get Remittance
Endpoint: **/api/0/remittance/get**

### Event Object


|Attribute |Type | Required | Description |
|-----|-----|----------|-------------|
|name|UUID|yes|Unique identifier for the source partner|
|description|String|yes|Source reference number of remittance|
|description|String|yes|Source reference number of remittance|
|description|String|yes|Source reference number of remittance|
|description|String|yes|Source reference number of remittance|
|description|String|yes|Source reference number of remittance|
|description|String|yes|Source reference number of remittance|
|description|String|yes|Source reference number of remittance|
|description|String|yes|Source reference number of remittance|
|description|String|yes|Source reference number of remittance|

	name = models.CharField(max_length=200)
	description = models.TextField()
	created_at = models.DateTimeField(auto_now_add=True)
	updated_at = models.DateTimeField(auto_now=True)
	is_approved = models.BooleanField(default=False)
	poster_url = models.ImageField(upload_to='images/', blank=True)
	is_premium = models.BooleanField(default=False)
	event_url = models.URLField()
	tags = models.ManyToManyField(Tag, related_name="event_list")
	sanggu_hosts = models.ManyToManyField(SangguHost, blank=True, related_name='event_list')
	office_hosts = models.ManyToManyField(OfficeHost, blank=True, related_name='event_list')
	org_hosts = models.ManyToManyField(OrgHost, blank=True, related_name='event_list')
