**All functions you can find in [high](https://github.com/lexborisov/myhtml/blob/master/include/myhtml/api.h) or [low](https://github.com/lexborisov/myhtml/blob/master/include/myhtml/) level API**

## Nodes
### Find nodes in Tree
```C
myhtml_tree_get_document
myhtml_tree_get_node_html
myhtml_tree_get_node_head
myhtml_tree_get_node_body
myhtml_node_first
myhtml_get_nodes_by_tag_id
myhtml_get_nodes_by_name
myhtml_get_nodes_by_attribute_key
myhtml_get_nodes_by_attribute_value
myhtml_get_nodes_by_attribute_value_whitespace_separated
myhtml_get_nodes_by_attribute_value_begin
myhtml_get_nodes_by_attribute_value_end
myhtml_get_nodes_by_attribute_value_contain
myhtml_get_nodes_by_attribute_value_hyphen_separated
myhtml_get_nodes_by_tag_id_in_scope
myhtml_get_nodes_by_name_in_scope
```

### Navigating by nodes
```C
myhtml_node_next
myhtml_node_prev
myhtml_node_parent
myhtml_node_child
myhtml_node_last_child
```

### Get node params
```C
myhtml_node_text
myhtml_node_namespace
myhtml_node_tag_id
myhtml_node_is_close_self
myhtml_node_raw_position
myhtml_node_element_position
myhtml_node_string
```

### Manipulation of nodes
```C
myhtml_node_namespace_set
myhtml_node_create
myhtml_node_free
myhtml_node_remove
myhtml_node_delete
myhtml_node_delete_recursive
myhtml_node_insert_to_appropriate_place
myhtml_node_append_child
myhtml_node_insert_after
myhtml_node_insert_before
myhtml_node_text_set
myhtml_node_text_set_with_charef
myhtml_node_string
```

## Attributes
### Find attributes in node
```C
myhtml_attribute_by_key
myhtml_node_attribute_first
myhtml_node_attribute_last
```

### Navigating by attributes
```C
myhtml_attribute_next
myhtml_attribute_prev
```

### Get attribute params
```C
myhtml_attribute_key
myhtml_attribute_value
myhtml_attribute_namespace
myhtml_attribute_key_raw_position
myhtml_attribute_value_raw_position
```

### Manipulation of attribute
```C
myhtml_attribute_add
myhtml_attribute_remove
myhtml_attribute_remove_by_key
myhtml_attribute_delete
myhtml_attribute_free
myhtml_attribute_namespace_set
myhtml_attribute_key_string
myhtml_attribute_value_string
```

## Token node
### Get token node
```C
myhtml_node_token
myhtml_callback_before_token_done_set
myhtml_callback_after_token_done_set
```

### Get token node params
```C
myhtml_token_node_tag_id
myhtml_token_node_text
myhtml_token_node_is_close_self
myhtml_token_node_raw_pasition
myhtml_token_node_element_pasition
myhtml_token_node_attribute_first
myhtml_token_node_attribute_last
```

### Manipulation of token node
```C
myhtml_token_node_string
```
