# Adding an organization and their relationships



For the first part we have to get the name of the organization

    $organizationName = $request->org_name;

After inserting the organization(using elequent) we are getting the id of the organization that was inserted and declaring a variable that has all the daughter organizations.

    $parentId = $parentOrganization[0]->id;
    $daughterOrganizations = $request->daughters;

Next stage is looping through all the daughter organizations to achieve two goals:

* Insert the daughter organization into the database if it does not exist already
* Add relationships so It's possible to know who is parent and who is the daughter

To achieve these goals we'll loop through the organizations, adding them to a daughter organizations array and insert them into the database.
This logic however will be separated into it's own method.

        public function insertDaughterParentOrganizations($organizations, $parentOrganizationId)
    {
        $daughterOrganizations = [];
        for ($i = 0; $i < count($organizations); $i++) {
            Organization::firstOrCreate(['name' => $organizations[$i]['org_name']]);
            $daughterOrganizations[] = ['name' => $organizations[$i]['org_name']];
        }
        
The method's first parameter takes daughter organizations and the second takes in a parent organization id.

Using the daughter organizations array we'll get their id values(using elequent) and add them to the organization relationships table with the parent organization id.
 
     $organizationsWithIds = Organization::whereIn('name', $daughterOrganizations)->get();
     for ($i = 0; $i < count($organizationsWithIds); $i++) {
            $parentIdwithDaughterIdArray[] = [
                'parent_id' => $parentOrganizationId, 'daughter_id' => $organizationsWithIds[$i]['id']
            ];
        }
Once daughter organizations and their relationships have been inserted into the database, those organizations may also have their own daughter organizations meaning we'll have to repeat the same process over again until all organizations and their respective relationships are accounted for.

    for ($i = 0; $i < count($organizations); $i++) {
                if (array_key_exists('daughters', $organizations[$i]) && count($organizations[$i]['daughters'])) {
                    $parentOrganization = Organization::where('name', $organizations[$i]['org_name'])->get();
                    $this->insertDaughterParentOrganizations($organizations[$i]['daughters'], $parentOrganization[0]->id);
                }
            }