
Summary
=====

The compiler attributes allow the developer to specify more context regarding a variable, structure definition or function.
With these hints, the compiler then is able to do better error checking and give warnings or to better optimize the variable access, function call, or get rid of function calls altogether.

Current Status
=====

The compiler's support for the following attributes is being checked for in during configure:
 * optimization (always*inline, const, pure, malloc, may*alias, noreturn)
 * data layout (align, packed)
 * interface definition, API (deprecated, visibility, weak alias)
 * hint for code analysis and debugging (format, nonnull, sentinel, unused, warn*unused*result)

Depending on the availability, the attribute's macros are defined
in `opal/include/opal*config*bottom.h`.

Developers Howto
=====

The developper may detect occasions, where it is worthwhile to specify hints to the compiler, such as aliasing information or where heavily used functions shouldbe inlined.
Functions and Variables should be chosen carefully, as some of these hints may not be correctly checked for by the compiler itself; some hints may also reduce performance, e.g. if always_inline is specified on a large function, which may blow the instruction cache, when referenced in many call-sites.

The following short description is just a summary of the available attributes; please see the [online gcc-manual](http://gcc.gnu.org/onlinedocs/gcc/), specifically the [attributes on functions](http://gcc.gnu.org/onlinedocs/gcc/Function-Attributes.html#Function-Attributes), [attributes on variables](http://gcc.gnu.org/onlinedocs/gcc/Variable-Attributes.html#Variable-Attributes) and [attributes on types](http://gcc.gnu.org/onlinedocs/gcc/Type-Attributes.html#Type-Attributes) for a thorough description.

### Optimization Attributes

 * always_inline

   This attribute forces the corresponding function to always be inlined, no matter what
   the compiler's internal heuristics say. Example:
```C
int square (int arg) *_opal*attribute*always*inline__;
```
 * cold
 
   See attribute hot below.
   One example may be:
```
*_opal*attribute*cold*_ int MPI_Finalize(void)
```
 * const

   The corresponding function does not use any other value, other than their arguments and have
   no side effects, except their return value. Functions may particularly not call any global
   memory. Same example as above.

 * hot

   Mark the function to be placed into the hot section upon linking (requires gcc > 4.2).
   This requires the compile options `-freorder-functions`.
   One example may be:
```
*_opal*attribute*hot*_ int MPI*Wait(MPI*Request * request, MPI_Status *status)
```
 * pure

   The function only depends on its arguments and (non-volatile!) global memory.
   Writing into global memory nevertheless is not allowed. Same example as above.

 * malloc

   To do better alias analysis, one may hint to the compiler, that this function is
   allocating new memory, therefore this memory cannot alias any other pointer.
   Good examples are:
```C
char * strdup (const char * string) *_opal*attribute*malloc*_; 
```
   or
```C
void *mca*mpool*base*alloc(size*t size, ompi*info*t *info) *_opal*attribute*malloc*_;
```
 * may_alias
  
   In contrast to the previously mention attribute, this attribute may be specified on 
   types, to disallow alias-analysis; using a pointer with such a type will assume aliasing.
   Good example may be found in  [gcc online manual on type attributes](http://gcc.gnu.org/onlinedocs/gcc-4.3.0/gcc/Type-Attributes.html#Type-Attributes).

 * noreturn

   Specify that this function will never return, enabling optimizations and dead-code removal 
   at the call-site.

### Data Layout Attributes

 * align

   Specify the alignment of the data; as this attribute has two forms, either with argument, 
   or without an argument (for maximum available alignment for the type in question),
   there exist two attributes:
```C
struct {
    char * name;
    int initialized *_opal*attribute*aligned*_(8);
}
```
   and
```C
struct {
     char * name;
     int initialized *_opal*attribute*aligned*max__;
}
```
 * packed

   To overcome alignment and padding, one may specify the packed attribute:
```C
struct *_opal*attribute*packed*_ my_struct {
     char * name;
     int initialized;
}
```
Note that not all compilers support these features, so they should not be used to overcome alignment and padding rules in heterogeneous situations.

### Interface Definition and API Attributes

 * deprecated

   In case an interface changes, one may warn users of the soon-to-be-deleted 
   functions or global variables.

 * visibility

   To reduce the amount of exported symbols, one may reduce the visibility of internal
   functions, as described in the [[Visbility|Visibility]]-section.

 * weak alias

   Just as `#pragma weak`, this enables weak aliasing of function names to other functions,
   as used in Open MPI's profiling interface definition.

### Code Analysis and Debugging Attributes

 * format

   This attribute specifies the type and parameter to be used for argument checking as is done on printf and alike.  It takes two numeric arguments: the first indicates which argument is the "format" argument (i.e., the string that basically indicates which vararg types should follow) and the second is the number of the first variadic argument.   Example:
```C
void opal*output(int id, const char *format, ...) **opal*attribute*format*_(*_printf*_, 2, 3);
```
 * nonnull

   This attribute specifies, that a certain argument in the function call must not be `NULL`. This allows easy checking at compile-time and hopefully less checking in the
   function internally.
   Example:
```C
int MPI*Comm*group(MPI*Comm comm, MPI*Group *group) *_opal*attribute*nonnull*all__;
```
   Additionally, you can check for specific arguments that should be non-null.  Example:
```C
void some*function(int a, char *b)**opal*attribute*nonnull*_(2);
```
 * sentinel

   Specify, that the last argument to a variadic function must be `NULL`; errors in doing
   so will result in warnings, when using `-Wformat`.
   As an example (which may also take `*_opal*attribute*malloc*_`):
```C
char *opal*os*path(bool relative, ...) *_opal*attribute*sentinel*_;
```
 * unused

   When compiling with `-Wunused` (or `-Wunused-function` for that matter),
   one often gets a myriad of unnecessary warnings on unused arguments. This is due to the
   system of MCAs, where a particular implementation does not require the argument.
   To discard such warnings, one may specify this attribute.
   Example:
```C
static inline int32*t ompi*ddt*is*acceptable*for*one_sided(
         const ompi*datatype*t* type *_opal*attribute*unused*_ )
      { return true; }
```
 * warn*unused*result

   Similar to `unused`, you can have the compiler warn you if the return of a function is ignored.  Although we should technically *never* ignore the return of a function, it's even more important when the function returns something that should be freed (for example).  Example:
```C
char *opal*argv*join(char **argv, int delimiter) 
        *_opal*attribute*malloc*_ *_opal*attribute*nonnull*_(1) *_opal*attribute*warn*unused*result*_;
```