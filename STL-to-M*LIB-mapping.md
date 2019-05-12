STL| M*LIB      | Comment
--------------|------------|-----------------------------
pair          | tuple      | Create a tuple of two fields
tuple         | tuple      | 
optional      | variant    |
variant       | variant    |
array         | NA         | Use plain array
valarray      | NA         | Not available
bitset        | bitset     |
string        | string     | Only char supported as character
NA?           | Bounded string |
vector        | array      |
list          | NA         | No doubly list available. Use singly or dual-push or intrusive list or deque
forward list  | list       | M*LIb lib is backward instead of forward.
NA            | dual push list | Use STL list
deque         | deque      | 
queue         | deque      | Use directly deque or dual push list
stack         | array      | Use directly array or list or dual push list
priority queue| prioqueue  |
set           | B+TREE / rbtree |
multiset      | NA         | Use set of list
map           | B+TREE / rbtree     |
multimap      | NA         | Use map of list
hash_set      | set        | 
hash_multiset | NA         | Use array (if you don't need to have equivalent keys adjacent in iteration) or dict of list.
hash_map      | dict       | 
hash_multimap | NA         | Use dict of list
unique_ptr    | NA         | Use plain old pointer instead
shared_ptr    | shared_ptr |
weak_ptr      | NA         |
NA            | Stored Hash Dict    |
NA            | Open Addressing Dict    |
NA            | Bounded LB Queue |
NA            | Bounded LB Stack |
NA            | Bounded LF MPMC Queue |
NA            | Bounded LF SPSC Queue |
NA            | SPSC LF Snapshot |
NA            | SPMC LF Snapshot |
NA            | MPMC LF Snapshot |
NA            | Bounded shared resource |
NA            | Concurrent<> |