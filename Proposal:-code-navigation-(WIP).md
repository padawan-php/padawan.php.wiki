# Possible functionalities

* Context aware definition search
  * use|alias awareness​ for types
  * jump to parent from anywhere in current class: **done**
* List closest implementing/extending classes|interfaces of current class|interface: **done for classes**
* List missing implementations if extending abstract class | implementing interface(s)

## API

There should be a generic response format so different applications like vim/sublime/xyz can process the response.

For implementing/extending classes:

- List of candidates
  - file
  - FQCN

Missing abstract|interface methods:

* Method signature