# Inserting organization

First part comes with getting the name of the organization from the request and inserting it into the database, the more complicated part comes with inserting daughter organizations.

An organization may have many daughter organizations and those daughter organization may even have their own daughter organizations, this part will be in its own method.


    $this->insertDaughterParentOrganizations($daughterOrganizations, $parentId);

Each daughter organization will be inserted through a for loop with elequent firstOrCreate method so we don't insert duplicate records.

        $daughterOrganizations = [];
        for ($i = 0; $i < count($organizations); $i++) {
            Organization::firstOrCreate(['name' => $organizations[$i]['org_name']]);
            $daughterOrganizations[] = ['name' => $organizations[$i]['org_name']];
        }

Another reason why this is in another method is because it needs to call itself.

    for ($i = 0; $i < count($organizations); $i++) {
                if (array_key_exists('daughters', $organizations[$i]) && count($organizations[$i]['daughters'])) {
                $parentOrganization = Organization::where('name', $organizations[$i]['org_name'])->get();
                $this->insertDaughterParentOrganizations($organizations[$i]['daughters'], $parentOrganization[0]->id);
                }
            }

# Retrieve organization's related organizations

Organizations daughter and parent organizations will be retrieved through the defined relationships within the organization model

    public function parents(): BelongsToMany
        {
        return $this->BelongsToMany(Organization::class, 'organization_relationships', 'daughter_id', 'parent_id',);
        }
        public function daughters(): BelongsToMany
        {
        return $this->BelongsToMany(Organization::class, 'oganization_relationships', 'parent_id', 'daughter_id');
        }
With these methods we'll get the id values of the organizations

Having all the id values will more easily make it easier to order all the organizations by name and limit how many are shown with pagination


     $organizationsWithUnknownRelationTypes = Organization::whereIn('id', $parentDaughterSisterIds)->select('id', 'name')->orderBy('name')->paginate(100)->all();

    foreach ($organizationsWithUnknownRelationTypes as $organizationWithUnknownRelationType) {

            foreach ($daughterOrganizationsIdArray as $daughterOrganizationId) {
                if ($organizationWithUnknownRelationType->id == $daughterOrganizationId) {
                    $organizationWithDaughterRelationType = $organizationWithUnknownRelationType;
                    $organizationWithDaughterRelationType['relationship_type'] = 'daughter';
                    $parentDaughterSisterOrganizationsWithRelationTypes[] = $organizationWithDaughterRelationType;
                    continue 2; //End the current loop and parent loop iteration
                }
            }
            foreach ($parentOrganizationsIdArray as $parentOrganizationId) {
                if ($organizationWithUnknownRelationType->id == $parentOrganizationId) {
                    $organizationWithParentRelationType = $organizationWithUnknownRelationType;
                    $organizationWithParentRelationType['relationship_type'] = 'parent';
                    $parentDaughterSisterOrganizationsWithRelationTypes[] = $organizationWithParentRelationType;
                    continue 2;  //End the current loop and parent loop iteration
                }
            }
            foreach ($sisterOrganizationsIdArray as $sisterOrganizationId) {
                if ($organizationWithUnknownRelationType->id == $sisterOrganizationId) {
                    $organizationWithParentRelationType = $organizationWithUnknownRelationType;
                    $organizationWithParentRelationType['relationship_type'] = 'sister';
                    $parentDaughterSisterOrganizationsWithRelationTypes[] = $organizationWithParentRelationType;
                    continue 2;  //End the current loop and parent loop iteration
                }
            }
        }

