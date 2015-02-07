
    * Atom Type Definition
    var a : int
    
    * Function Type Definition
    var a : (int, int)->int
    var a : (int, int)->( (int, int)->int )
    var a : ( ((int, int)->int), int)->( (int, int)->int )
    
    * List Type Definition
    var a : {} // list type (multi type list)
    var a : { int ... } // list type ( int type list)
    var a : { name1: int name2 : int }
    
    * List Reduce Type Definition
    var a : ()->int { }
    var a : (int, int)->int { }
    var a : (int, int)->int { name1: int name2: int }
    var a : ( ((int, int)->int), int)->int 
    {
    	name1: int
    	name2: ((int, int)->int) {}
    }
    
    * interface ( name-type mapping )
    interface a : ( ((int, int)->int), int)->int 
    {
    	name1: int
    	name2: ((int, int)->int) {}
    }

