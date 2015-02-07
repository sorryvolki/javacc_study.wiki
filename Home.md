
    ':' directive는 compile tile에 정의되는 내용을 기술한다.
    - ref에 대한 type checking 지시자.
    - interfae의 interface expression 간의 mapping 
    - class, method에 대한 정의

    1) ref에 대한 type checking 지시자.
    ref <ref name> : <list if def>     // <ref name>은 <list if def>로 type checking 해라 
    ref <ref name> = <expression>      // <ref name>은 <expression>의 reduce 결과를
                                       // reference.
    ref <ref name> : <list if def> = <expression> 

    * Interface Expression 예제

    - Atom Type
    ref a : int
    
    - Function Type
    ref a : (int, int)->int  // 2개의 int를 인자로 받아서 int를 반환하는 함수
    ref a : (int, int)->( (int, int)->int ) // 2개의 int를 인자로 받아서 함수를
                                            // 반환하는 함수
    ref a : ( ((int, int)->int), int)->( (int, int)->int ) 
             // 함수를 인자로 받아서 함수를 뱉어 내는 함수
    
    * List Type
    ref a : {} // list type (multi type list)
    ref a : { int ... } // list type ( int type list)
    ref a : { name1: int name2 : int }
    
    * List Reduce Type
    ref a : ()->{}  // list를 반환하는 함수
    ref a : (int, int)->{} // 2개의 인자를 받아서 list를 반환하는 함수
    ref a : (int, int)->{ name1: int name2: int}
                    // 2개의 인자를 받아서 2개의 named element를 갖는 list를 반환하는 함수      
    ref a : ( ((int, int)->int), int)-> 
    {
    	name1: int
    	name2: ((int, int)->int) {}
    }
       // 2개의 인자(함수, 인자)를 받아서 2개의 named element(int, 함수)를 갖는 list를
       // 반환하는 함수      
    
    2) interfae의 interface expression 간의 mapping 

    interface <if name> : <interface expression> 

    interface a : (((int, int)->int), int)->int 
    {
    	name1: int
    	name2: ((int, int)->int) {}
    }

    interface a : ( ((int, int)->int), int)->( (int, int)->int )
      // 함수를 인자로 받아서 함수를 return하는 interface 정의
    
    ref b : a  // type checking은 interface 'a'로 정의됨

    interface a : ( int, int)->a // interface는 recursive하게 정의 가능


    3) class, method에 대한 정의
  
    class <ID> : ( <parameer list> ) -> <interface expression> { class body } 
  
    class a : ( ref a:int, ref b:int) -> int { a }
    class a : ( ref a:int, ref b:int) -> ( ()->{} ) { a }
  
    method <ID> : <method interface expression>  { method body } 
    
    * method interface와 list interface expression은 다르다.
    - method interface는 list를 어떤 방식으로 호출하는 가를 규제하고.
    - list interface는 list가 어떻게 정의되어 있는가를 규제한다.
    
 
    def a : (int a)->int { reduce a } 
    * reduce는 현재 list가 reduce될 ref를 정의한다. 
    * return은 method가 반환할 ref를 정의한다. 
 


