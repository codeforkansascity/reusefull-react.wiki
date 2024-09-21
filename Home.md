Welcome to the reusefull-react wiki!

To run the code locally, use "npm run dev"

### DevOps
* When you push changes up to the repository, a github action runs to build the code and deploy it to Netlify.  We the result here: https://reusefullreact.netlify.app/

Asof 2024.9.21 here is the new REST endpoint for the list of Charity Types.  This calls an AWS Lambda written in C# that hits the actual Types table in the database to retrieve the data.  https://72m57zkngqsdsomp6ameqd2c6u0wqflv.lambda-url.us-east-2.on.aws/ 

[[AWS Lambda Programming]]