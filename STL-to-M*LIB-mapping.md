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
multiset      | NA         | Not available
map           | rbtree     |
multimap      | NA         | Not available
hash_set      | set        | 
hash_multiset | NA         | Not available
hash_map      | dict or oa_dict     | It depends on the required performance.
hash_multimap | NA         | Not available
unique_ptr    | NA         | Not available. Use plain old pointer instead
shared_ptr    | shared_ptr |
weak_ptr      | NA         |
