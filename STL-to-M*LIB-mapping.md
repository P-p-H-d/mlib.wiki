STL| M*LIB      | Comment
--------------|------------|-----------------------------
pair          | tuple      | Create a tuple of two fields
tuple         | tuple      | 
optional      | variant    |
variant       | variant    |
array         | NA         | Use plain array
valarray      | NA         | Not available
bitset        | bitset     |
string        | string     | Only char supported
vector        | array      |
list          | list or i-list or deque | No doubly list available. Use singly or intrusive list or deque
slist         | list       |
deque         | deque      | 
queue         | buffer     | Fixed size for buffer and thread safe
stack         | buffer     | Fixed size for buffer and thread safe
priority queue|prioqueue   |
set           | set        | Use hash version instead
multiset      | NA         | Use set of list
map           | rbtree     |
multimap      | NA         | Use map of list
hash_set      | set        | 
hash_multiset | NA         | Use set of list
hash_map      | dict or oa_dict     | It depends on the required performance.
hash_multimap | NA         | Use dict of list
unique_ptr    | NA         | Use plain old pointer instead
shared_ptr    | shared_ptr |
weak_ptr      | NA         |
