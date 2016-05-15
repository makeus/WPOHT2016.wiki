# Application

The application is a housing portal based on the API provided by [Oikotie asunnot](http://oikotie.asunnot.fi). The application utilities the api to fill the database with cards in a format to be used on the site. Using a custom database enables the usage of other similar apis in the future.

The application is a ruby on rails application with bootstrap and react. ReactJS was chosen to practice the framework. Bootstrap was chosen similarly.  

## Running quirks

When user requests the search page, the set api is called with the given parameters parsed into proper format. With each card returned from the api, the database is checked wether card has been modified recently (1h at default). If not, data returned from the api is parsed and inserted to the database. Cards with the id returned from the api are returned as search results. This means actual filtering of the search form is done with the api. 

## Frameworks

The [Oikotie asunnot](http://oikotie.asunnot.fi) is accessed with HTTParty. Front end uses ReactJS and Bootstrap with the rails asset pipeline together with Uglifier and Autoprefixer. The site uses turbolinks with page transitions and nProgress with turbolink loading display.  

## Database structure

![db](https://raw.githubusercontent.com/makeus/WPOHT2016/master/doc/db.png)

The database structure consists of the card and its properties. Each card represents a housing listing. These cards then have different properties ranging from media and location to generic features such as price. Contact table is used to store contact request done in the site. At the current implementation, the contact requests are not sent further.

## Testing

Testing was done with rspec. Acceptance testing was done with capybara. Coverage on the ruby parts is measured with coveralls and SimpleCov. A the time of writing was at 100%. The testing of ReactJS components was tested with capybara. Coverage for frontend wasn't measured.

# Continuous integration

[Travis CI](https://travis-ci.org/makeus/WPOHT2016) was used in continuous integration. Travis ran tests and deployed to [Heroku](http://heroku.com) with each commit to master. Travis also informs coveralls with the coverage received with SimpleCov.

# Problems 

The page load times are very high which is caused by the amount of database queries together with the relative slow api requests. To improve the load times caching of the api results and eager loading is used. The progress bar of the turbolinks was also used to show progress to the user.

# Work log

| Date | Time  | Comment |
| ------------- | -----------| ------------- |
| 23.04.2016  | 4h  | Setup  |
| 24.04.2016  | 8h  | Database design, models  |
| 30.04.2016  | 6h  | HttpParty, response setups, unit-testing for api retrieval  |
| 05.05.2016  | 12h | Response parsing and mapping to database + unit tests|
| 12.05.2016  | 5h  | Response parsing fixes, react and bootstrap inclusion |
| 13.05.2016  | 8h  | Card page, search page, search form + navigation styling + unit testing |
| 14.05.2016  | 8h  | Search from parsing, search results display + acceptance / unit testing |
| 14.05.2016  | 8h  | Fixes to issues + testing to 100%, documentation |