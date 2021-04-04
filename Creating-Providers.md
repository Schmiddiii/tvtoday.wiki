# The trait `Provider`

To create a new provider, you have to implement the trait `Provider` defined in `src/model/provider.rs`. Please do that in a separate file in the folder `src/model/providers/`. To implement the trait, please take a look at the struct `TvSpielfilm` implementing `Provider` in `src/model/providers/tv_spielfilm.rs`. As the trait has `async` functions, don't forget to put `#[async_trait]` in front of the implementation.

## `fn new() -> Self`
This function should create a new object used as the provider.

## `fn clone(&self) -> Self`
This function should clone the given provider.
The `#[derive(Clone)]` can not be used as `Provider` needs to be `Sized`.

## `async fn get_program(&mut self) -> Result<Program, Error>`
This is the main function of the trait. It will get bulk information about the program of today.
As this function will probably need to access the internet, this function is `async`. 
Please note, that this function should only get web-content a single time and not visit one website for every movie. This is for performance reasons. If you need to visit a separate website for every movie, consider the function `get_more_information`.
To access the website, `TvSpielfilm` uses [reqwest](https://docs.rs/reqwest/0.11.2/reqwest/index.html), but you can use any method you favor. If any errors accessing the internet or parsing the website occure, you should return a `Err`. The implementation of `TvSpielfilm` uses [scraper](https://docs.rs/scraper/0.12.0/scraper/) to read information from the website, but you may use any method you like. 

To create a `Program`, first use `Program::new()` and then use the `add` function to add a `Channel` in conjunction with a `Movie` to the program.

To create a `Channel` use `Channel::new()` with the given channel name.
You can also give a icon to the channel using `set_icon`. This method wants a `RgbaImage` from the crate [image](https://docs.rs/image/0.23.14/image/).

To create a `Movie` use `Movie::new()` with the movie title or you can also use a builder `MovieBuilder` with the provided `with_` methods.

## `async fn get_more_information(&self, movie: &Movie) -> Movie`
This function will add information to the given movie by accessing the web again.
It might be used if some information about the movie may only be accessed on a separate website.
You can save the url for more information about the movie in a `HashMap` in your implemented `Provider`.
If any erros occure or you could not get any more information about the movie, return the given movie.

# Using your provider
This applicaton currently only supports one provider at a time.
To switch the provider from `TvSpielfilm` to your provider, change `TvSpielfilm` with your provider name in the `main.rs` file.