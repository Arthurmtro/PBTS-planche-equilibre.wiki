# Fiche de tests

## Tests 1
### Fetch Server Status
### Should respond with a 200 status code

We simulate a request to the route: get `/fetch-status`

### Expected to return status code 200

***

## Tests 2
### Init cylinder
### Should respond with a 200 status code

We simulate a request to the route: get `/init`

### Expected to return status code 200

***

## Tests 3
### Create Profile
### Should respond with a 200 status code

We simulate a request to the route: post `/create-profile`
with params


`
{
  label: "jest test of the dead",
  actions: [
  { cylinderId: 0, commands: [{ action: "stop", time: 8975, speed: 1, opening: 1 }] },
  { cylinderId: 1, commands: [] },
  { cylinderId: 2, commands: [] },
 ],
}
`

### Expected to return status code 200

***

## Tests 4
### Create Profile with error
### Should respond with a 400 status code because their is no commands

We simulate a request to the route: post `/create-profile` with an error "No commands"
with params
`{
  label: "jest test of the dead"
}`

### Expected to return status code 400

***

## Tests 5
### Delete Profile
### Should respond with a 200 status code

We simulate a request to the route: get`/delete-profile?fileName=jest_test_of_the_dead`

### Expected to return status code 200