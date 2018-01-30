This app uses the SOAP protocol. It is intended to be an interface to the local/regional openDatabase of natural parks.

    @WebMethod String getHelloWorldAsString(String name);
Its here for testing and ping-purposes. It is non-influent for the workings of the application.

    @WebMethod List<Park> getParkList();
Returns the list of all the existing parks in database.

    @WebMethod Park addPark(Park park);
Adds a new Park to the database. The ID is assigned by the application and it will be returned within the new Park entity.

    @WebMethod Park updatePark(Park park);
Updates a park already present in the database. You cannot update a park's ID. Returns the updated park.

    @WebMethod Park getParkById(Integer id);
Returns the Park stored with the given ID.

    @WebMethod List<Park> getParkByName(String name);
returns a list of parks which satisfy the following non-case-sensitive statement:
Park name contains given string
OR Park "Comuni" contains given string


# A PARK is defined as:
    Integer id;
Automatically generated;

    String parco;
Park name E.G. "Stelvio"

    String nome;
Complete park name E.G. "Riserva Nazionale del Parco dello Stelvio"

    Float superficie; 
Size of the park in hectars

    String comuni;
Local jurisdictions included in the park's area

    String provincie;
Provinces included in the park's area

    String provvedimento;
Law number describing the park as a protected environment

    String elencoUfficiale;
Other law stuff (Unknown)

    String altreInformazioni;
Other info present in the database, such as website, email, notices or none

    String indirizzo;
address of the park's legal place.

    String gestore;
Who is in charge of the park

    String email;
Email of the park's authorities.