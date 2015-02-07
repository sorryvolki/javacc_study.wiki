
    ':' directive는 compile tile에 정의되는 내용을 기술한다.
    - ref에 대한 type checking 지시자.
    - interfae의 interface expression 간의 mapping 
    - class, method에 대한 정의

    1) ref에 대한 type checking 지시자.
    ref <ref name> : <if def>     // <ref name>은 <type def>의 Type을 가지므로 Type을 Checking 해라..
    ref <ref name> = <expression> // <ref name>은 <expression>의 reduce 결과를 reference 한다.
    ref <ref name> : <if def> = <expression> 

    * Atom Type
    ref a : int
    
    * Function Type
    ref a : (int, int)->int
    ref a : (int, int)->( (int, int)->int )
    ref a : ( ((int, int)->int), int)->( (int, int)->int )
    
    * List Type
    ref a : {} // list type (multi type list)
    ref a : { int ... } // list type ( int type list)
    ref a : { name1: int name2 : int }
    
    * List Reduce Type
    ref a : ()->int { }
    ref a : (int, int)->int { }
    ref a : (int, int)->int { name1: int name2: int }
    ref a : ( ((int, int)->int), int)->int 
    {
    	name1: int
    	name2: ((int, int)->int) {}
    }
    
    2) interfae의 interface expression 간의 mapping 

    interface <if name> : <interface expression> 

    interface a : (((int, int)->int), int)->int 
    {
    	name1: int
    	name2: ((int, int)->int) {}
    }

    3) class, method에 대한 정의

