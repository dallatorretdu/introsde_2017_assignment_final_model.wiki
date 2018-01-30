This app uses the SOAP protocol. it is intended as an interface to a Local/Regional Open Database.

    @WebMethod List<Shed> getShedList();
Returns a List of all the Sheds contained in the Database.

    @WebMethod Shed addShed(Shed Shed);
Inserts a new Shed to the database. You cannot chose a given ID.

    @WebMethod Shed updateShed(Shed Shed);
Updates a Shed already present in the database. ID cannot be changed.

    @WebMethod Shed getShedById(Integer id);
Returns the Shed with the given ID.

    @WebMethod List<Shed> getShedByName(String name);
Returns a list of sheds which satisfies the following non-case-sensitive statement:
Shed name contains the given string
OR Shed 'località' contains the given string
OR Shed 'comune' contains the given string

# A SHED is defined as:
    Integer id;
Automatically generated ID

    String nome;
Name of the shed

    String localita; 
Naming of the place where the shed is located

    String comune;
Jurisdiction where the shed is located

    String settore_alpino;
Alps sector where the shed is located

    String web;
Website/contacts of the shed's owners if any.

    Float anno;
Year of construction

    Float quota;
Altitude of the shed

    Float letti;
Number of full-size beds

    Float cuccette;
Number of small beds or military beds.

    Float tavolato;
Unknown data

    Float invernale;
Unknown data >0

    String tipologia;
Rifugio or Bivacco: Hotel vs Hut

    String regione;
Region where the shed is located.