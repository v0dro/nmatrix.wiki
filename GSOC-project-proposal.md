# Project Proposal

## Title

Plug-in system for Nmatrix to interface with multiple libraries and abstraction of ATLAS/CLAPACK bindings to a separate gem.

## Abstract

Linear Algebra wrappers over ATLAS and LAPACK are currently bundled with nmatrix, introducing code bloat and pain in installation. Users need to install these packages themselves, and go thorough much hassle. Adding new interfaces to libraries apart from ATLAS/LAPACK is also a problem.

There is a need to make nmatrix more extensible, scalable and more accessible to a wider variety of users and individual needs. This project aims to fulfil that.

I plan to address these problems with a two-fold solution:

* Develop a plug-in system for nmatrix to allow easy construction of extensions to any library while maintaining compatibility with nmatrix data types and core APIs.
* To abstract all the LAPACK linear algebra bindings into a separate gem and thereby demonstrate the plug-in system.
## Technical Details

### Plug-in system for nmatrix

The plug-in system for nmatrix will allow anyone to extend the functionalities of nmatrix by creating bindings to other libraries while being able to leverage the power of the nmatrix C and Ruby API.
The system will involve equipping nmatrix proper with a means to load functions written in the plug-in into the NMatrix class such that those functions are callable on NMatrix itself, thus freeing users from recalling plug-in names, anomalies and argument specifics while calling the functions. The plug-in system will take full advantage of Ruby's open classes for this purpose.
I will explain my thoughts on this with an example:
* Based on recent discussions with mentors, I have come up with another way to implement the plug-in system. This approach is not based on the domain specific modules discussed below and is inspired by the manner in which Rails loads middlewares.
* The plug-in system will allow loading of functions present in the plug-in (which will be a separate ruby gem) into the main NMatrix gem so that users will be freed from referring to library names and supplying the many confusing arguments these functions expect. Things will be simplified greatly.
* To demonstrate, say we have a linear algebra plug-in for nmatrix that will be an interface to the LAPACK C library. This plug-in is called nmatrix-lapack and the LAPACK functions that it exposes are housed inside a module Nmatrix::LAPACK in the plug-in, along with the C source code of LAPACK libraries, which will be supplied with the plug-in for easing installation.
* The functions that are exposed inside NMatrix::LAPACK are one-to-one mappings to the equivalent LAPACK C functions, i.e. they take exactly the same arguments that the C functions take. For example a wrapper around ?gesv will look like:
``` ruby

class NMAtrix
 module LAPACK
   def solve n, nrhs, a, lda, ipiv, b, ldb, info
     __solve__ n, nrhs, a, lda, ipiv, b, ldb, info # C accessor function for calling ?gesv
     end
   end
 end
```

* There will be another set of methods that will exist inside a module called NMatrix::LAPACK::UsableFunctions that will house a more usable variety of the one-one mapped ruby functions. These functions will be callable on the NMatrix class and will be the ones that will be loaded into NMatrix by the plug-in system. These methods in essence will be wrappers over the ruby interfaces present in NMatrix::LAPACK. So a wrapper around the above 'solve' function will look like:
``` ruby

class NMatrix
   module LAPACK
     module UsableFunctions
       def solve b
         # Curate arguments to send into 'solve' function...
         NMatrix::LAPACK.solve n, nrhs, self, lda, ipiv, b, ldb, info
       end
     end
   end
 end
```
* This will create two levels of API's for all functions in all bindings – a lower level API contained in the plug-in module that imitates the actual functions argument for argument and a higher-level Rubyesque API that gets loaded into the main Nmatrix class.
* To facilitate the loading of plug-ins for users, the nmatrix core gem will be added with a new class called `NMatrix::Plugins`, that will sport a method called 'use', which will take in the module name of the plug-in and any specific functions that the user might want to load into nmatrix.
This approach will work just like Rack middleware loading, thus a sample code to load functions from plug-ins present in NMatrix::CLAPACK and NMatrix::FFTW would look like:                 
``` ruby
 NMatrix::Plugins.new do
   use NMatrix::CLAPACK
   use NMatrix::FFTW
 end
```
* This will also let users select different functions from different modules. So say for example, I want QR factorization from a plug-in called nmatrix-lapack and LU factorization from another plug-in called nmatrix-accelerate, but I dont want to remember what libraries I'm referring to all the time and I want those functions callable on nmatrix. So I just say something like:
``` ruby

NMatrix::Plugins.new do
   use NMatrix::LAPACK, functions: [:qr_factorization]
   use NMatrix::Accelerate, functions: [:lu_factorization]
 end
```
* A mandatory requirement for a plug-in will be that it must define a method called `load_methods` that will load the functions present in NMatrix::LAPACK::UsableFunctions into the NMatrix class, thus making them callable on NMatrix objects. This method will be called by the 'use' method internally. The `load_methods` function inside NMatrix::LAPACK would look like:
``` ruby

def load_methods opts
  if opts[:functions]
    load_specific_functions opts[:functions]
  else
    NMatrix.include NMatrix::LAPACK::UsableFunctions
  end
end
```
Please find a detailed code example of this plug-in system workflow in this gist: https://gist.github.com/v0dro/a69575f9b1c242627057#file-alternate-implemetation-for-plug-in-workflow. The gist also contain mock implementations of all the functions that the plug-in system will depend on.
To see a detailed summary and code sample of the overall architecture of the plug-in system please see this gist: https://gist.github.com/v0dro/a69575f9b1c242627057#file-plug-in-architecture

The plug-in system will make it very simple to extend nmatrix with any library and still keep the code maintainable and clean. So if a FORTRAN interface to ruby shows up in the future, that code can be kept separate from nmatrix, and still be compatible with it.

Shell scripts for installing nmatrix with certain plug-ins will be provided. These will be updated as new plug-ins become available.

Think of the plug-in system as an iPhone, providing basic functionality by itself but its real magic can be seen when you use it with apps. You don't need to be working on the iPhone team to make an app and increase the device's usability, you can be a layman and do it too.

### Abstraction of BLAS/LAPACK bindings

In this sub-project I will separate all LAPACK bindings currently present in nmatrix to a separate gem called nmatrix-lapack. This plug-in (nmatrix-lapack) will have nmatrix as a runtime dependency. The source of the LAPACK and BLAS C interfaces will ship with the plug-in, thus an appropriate C interface to LAPACK and BLAS must be chosen based on its portability, ease of installation and speed of calculation.

There are a couple of options to choose from when it comes to choosing a LAPACK/BLAS C interface. I have done quite a bit of research in this area already, and have written a detailed explanation along with benchmarks for each potential interface in this blog post. I have also started building proof-of-concept gems for each binding listed below to realistically compare the pros and cons of each. Find their source code here. Here's a brief summary of every possible option that I've considered:
* CLAPACK with openBLAS - CLAPACK is the f2c'd version of LAPACK. Compiling it against the CBLAS of openBLAS makes it faster. The problem with this is that it does not by default handle bridging the gap between C and FORTRAN code, which forces you to write any interoperability code by yourself (for example converting between C row-major form and FORTRAN column-major form), in turn making things ugly and reducing speed. To top it all, CLAPACK is no longer maintained. This is the slowest and clumsiest of the 4 approaches and is not recommended.
* LAPACKE with openBLAS - LAPACKE is the 'official' C interface to LAPACK. Therefore, it is designed such that interfacing between C and FORTRAN is simple and fast. This approaches combines the ease of installation of openBLAS and the power of the LAPACKE interface. It is most effective for shipping alongwith the gem. It is reasonably fast and takes care of interfacing between C and FORTRAN without any hassle.
* CLAPACK with ATLAS - This is the approach that is currently followed in nmatrix. It is the fastest but most tedious to get up and running. The biggest problem is that the default CLAPACK interface to ATLAS is severely limited in the number of functions that it exposes. The API to LAPACK is not complete. It is also no longer maintained. There is also a lot of ambiguity as to the correct binaries that can be actually be used and a lot of installation and uninstallation is necessary to make this actually work. It is also very difficult to get this working on all platforms.
* LAPACKE with ATLAS - This approach involves supplying the LAPACKE source with the gem and then linking against the system installed ATLAS. This is faster than LAPACKE with openBLAS by ~10 ms. Since ATLAS and openBLAS have exactly the same external API, it is possible to compile LAPACKE with either openBLAS or ATLAS.
Based on the above considerations, here's my preferred solution to the problem:

ATLAS appears to be a faster BLAS implementation than openBLAS but is much difficult to install (my computer faced a thermal shut down twice when trying to compile it, I finally resorted to binaries from the debian repositories. Plus those questions during compilation aren't what I would expect when I say 'gem install nmatrix-lapacke').

LAPACKE is a better LAPACK interface than CLAPACK because a good thought has been given to the limitations of interfacing C with FORTRAN. In other words, its not just a translation from one language to another, its actually meaningful. It also exposes the entire LAPACK interface and is actively maintained.
Therefore I would say include the openBLAS and LAPACKE source with the gem, and let user's optionally specify their own ATLAS installation (the libatlas, libblas and libcblas binaries) with ENV variables before installing nmatrix-lapacke if they want to link the LAPACKE interface with ATLAS (and achieve more speed). By default, the gem will compile with openBLAS as the BLAS implementation and LAPACKE as the LAPACK interface, both of whose sources will ship with the gem code.

This will ensure both ease of installation and speed if you want to go through the pains of installing ATLAS. Plus you won't need to remove liblapack.so like you need to now. Your numpy installation will still work.
The only overhead involved will be that user's computer will require C and FORTRAN compilers installed. But I don't think that should be much of a problem.
The new nmatrix-lapack gem will be first plug-in for nmatrix and will be a great demonstration of the capabilities of the plug-in system.

If a user has her own implementation of CBLAS/LAPACKE installed on her computer and does not want the gem to compile these libraries again, she can just point to the relevant header files with environment variables, this will skip compilation.

In the future if a CLAPACK interface is also required, the nmatrix-lapacke gem can be easily forked and modified to support it. This can be another nmatrix plug-in. The APIs of CLAPACK and LAPACKE are quite identical for this to proceed smoothly.

### Removal of LAPACK bindings from nmatrix

Once the LAPACK bindings are ready in a separate gem, I will remove all traces of LAPACK from nmatrix. Nmatrix proper will be left with the core nmatrix Ruby and C API and its plug-in management system. All other functionality will be managed by plug-ins as when they become available. In short, all the code related to IO, data storage and retrieval will be kept in nmatrix itself, everything relating to LAPACK/BLAS bindings will be removed.

Heavy integration tests in C and Ruby will ensure that future releases don't break anything in the coupling between nmatrix and its plug-ins. The integrity of the nmatrix C and Ruby API will also be maintained this way.

Nmatrix-lapacke will be the first plug-in for nmatrix and will be a great demonstration of the new system, supplying basic functionality in one library and advanced linear algebra features with plug-ins.

### Exposing remaining LAPACK/BLAS functions

I will fill up any remaining time during the GSOC period (if that becomes possible) by writing wrappers for as many LAPACK and BLAS functions as would be possible.

### Testing nmatrix and its ecosystem

One problem when making changes to nmatrix would be the fact that any changes to nmatrix might potentially break something in the plug-ins of the nmatrix ecosystem. In order to mitigate the damage that this might cause it very essential to have a comprehensive test suite that will be able to test a freshly changed nmatrix with its existing plug-ins.

To create a robust testing mechanism, I propose a two-tier solution:

* Add all nmatrix plug-ins as development dependencies on nmatrix and have an integration testing suite built into nmatrix that will test the coupling between nmatrix and its plug-ins (stuff like the `load_methods` function etc.).
* To further test that nothing breaks in the core API of existing plug-ins as a result of changes in nmatrix, we will have a rake task called 'rake testall' that will download the sources of every plug-in created so far and store them in a folder '.nmatrix-plugins'. Each plug-in will be stored in its own source directory and the rake task will drill down into each directory and run the plug-in's specs against the newly changed nmatrix. The rake task will be made such that it collects the exit signals of every rspec command that it runs and returns a net result. This way we only need to store the link of the repo of each plug-in in the nmatrix Rakefile, and every time a user or TravisCI runs 'rake testall', he will get bleeding edge versions of plug-ins. Of course the plug-in will be downloaded after first checking if there are any changes between the remote plug-in repo and the one that the user might have downloaded before. This downloaded folder will automatically be added to gitignore to none of the user's present config will be affected.

## Final Deliverables:

* nmatrix-lapack – a new SciRuby gem containing LAPACK/BLAS bindings.
* New improved nmatrix containing the plug-in system and stripped of all LAPACK/BLAS bindings. Nmatrix-lapack as the first plug-in.
* Shell scripts and documentation for plug-in users and authors. Also a plug-in mock up gem that will clearly show the architecture of a plug-in.
* (Optionally) more LAPACK/BLAS bindings for nmatrix-lapack than are already exposed with nmatrix to create a complete linear algebra library.
Please see a diagram of the plug-in system working with the nmatrix-lapack extension here: https://www.dropbox.com/s/jikna19p1ien5q1/nmatrix-clapack%20arch%20diagram.jpg?dl=0

### Useful Links:

Find a gist containing useful links and code examples here: https://gist.github.com/v0dro/a69575f9b1c242627057

### Notes:

LAPACKE is licensed under a modified BSD-styled license and its authors encourage people to include the source in scientific packages, as is seen on this link: http://www.netlib.org/lapack/#_licensing.
OpenBLAS is licensed under the BSD license and is compatible with BSD 2 clause.
LAPACKE can be compiled with openBLAS or ATLAS.

## Use Case

Mr. Foo is a scientist wanting to perform fast linear algebra calculations in Ruby. He just browses to the nmatrix README, and sees a 'curl' command line statement for installing useful linear algebra software in Ruby. He just executes that statement in his command line, which eventually downloads a shell script that installs nmatrix and nmatrix-lapack on his machine without any intervention on his part. He then reads the docs for performing linear algebra operations in Ruby and reads about the plug-in system. Thrilled at this prospect, he sees the functions that nmatrix-lapack loads into Nmatrix and starts using them right away.

## Benefits

Plug-in system will create an entire ecosystem of scientific libraries for Ruby depending on nmatrix for storage and retrieval of data.

Plug-ins will greatly simplify the installation process and make nmatrix highly extensible and scalable. Programmer effort for creating new functionality will be reduced substantially. Nmatrix will be easily extensible. Maintainability will increase. Focus on integrating different components rather than maintain a huge software monolith.

Simplification of nmatrix code base and installation procedures will attract more developers and users.

No need of changes to nmatrix for increasing non-core functionality.

Project Timeline

Community bonding

I will use this time for gaining a top level understanding of all the different math functions that are exposed via CLAPACK and ATLAS that are to be implemented in nmatrix-lapack and will use that knowledge to create a good and intuitive user interface for those functions. I will also research interfaces to these functions in other languages like Python and R, and see what can be learned from them, which can implemented here.

I will also go over the software design of other related linear algebra software (like numpy) and try to propose a (possibly) better design than what I have put forward in this proposal.

Thus the community bonding period will primarily be used for engaging with the mentors and exploring and finalizing the design of the software to be created during the coding period. Once this step is complete, the actual programming will just be about filling the right code in the right places.

I will be mostly free during this period so will start coding as soon as the design has been finalized.

Coding Period

Week 1 - Implement the new plug-in design of the nmatrix-lapack gem, write rudimentary placeholder tests to make sure all plug-in modules are up and running. Start importing CLAPACK functions from nmatrix.

New files will be created and assigned specific tasks, for example, deciding where will bindings to CLAPACK functions reside and where will the logic deciding the dtype specific LAPACK function calls reside. This will create a scaffolding for all plug-ins to follow and hence will be very important from a design point of view. During this time I will lay down a coding convention which I will follow throughout the GSoC period. Since the nmatrix C/C++ API is going to remain the same irrespective of changes to nmatrix, the new plug-in nmatrix-lapack will be built by keeping nmatrix in its present form as a dependency.

Once tests for defining the design are place (mostly simple 'describe' and 'context' blocks), I will create the related files and start porting the already present CLAPACK functions (notably getrf,potrf,getrs,potrs,getri,potri,laswp and lauum) from nmatrix. I would like to drop functionality for rational numbers here, since that is to be removed anyway and it would add to unnecessary code bloat and maintainence burdens.

To see what the plug-in architecture will be actually be like, see this gist: https://gist.github.com/v0dro/a69575f9b1c242627057#file-plug-in-architecture

Week 2 - Finish importing and testing CLAPACK.

This week will finish off importing CLAPACK bindings from nmatrix.

All the functions, including the ones that will be loaded into the nmatrix class (belonging to NMatrix::LAPACK::UsableFunctions) will be completely tested and documented (rdoc style docs).

Testing will include two sets of tests: one set for testing the one-on-one Ruby bindings residing inside NMatrix::LAPACK and the other for testing the functions in NMatrix::LAPACK::UsableFunctions. An environment similar to the plug-in system will be created for now, which load functions into the NMatrix class. This testing mechanism will be part of the testing guidelines for plug-ins.

Most of the tests for LAPACK and ATLAS functions are already in place in nmatrix, so I will work towards reusing as much code as possible.

Week 3 - Create and test bindings for existing ATLAS functions.

The ATLAS functions currently existing in nmatrix will be ported to the plug-in. These functions will also have proper loadable variants inside NMatrix::ATLAS::UsableFunctions.

Again, I will completely test and document these functions in this week itself.

Week 4 - Finish the nmatrix-lapack plug-in.

I will use this week for anything that gets left out during the previous 3 weeks and for additional scrubbing and beautification of code. Finishing touches like a proper README file and/or contributing guidelines etc. will be added to the gem, alongwith testing guides etc.

This will also serve as a buffer period in the unfortunate case that any of the above tasks take longer than expected.

Week 5 - Design the plug-in system and finalize the design by writing tests

This week will involve consulting with mentors and designing and finalizing the nmatrix plug-in system. New tests will be written in nmatrix that will finalize the plug-in system workflows and define the placement and usage of methods that are mandatory for the plug-in system to work (for example the `load_methods` function as demonstrated above).

The plug-in system workflow and general class structure will look like this: https://gist.github.com/v0dro/a69575f9b1c242627057#file-alternate-implemetation-for-plug-in-workflow

Deliverable for mid-term review -> A working nmatrix-clapack gem made with the plug-in architecture and a plan for the plug-in system in nmatrix.

Week 6 - Remove all traces of CLAPACK/ATLAS bindings from nmatrix

In this week I will focus on removing all traces of CLAPACK and ATLAS from nmatrix. We will be left with a gem whose sole job will be storage and retrieval of data. Some of the already hand-implemented math functions will be left in nmatrix (like solve, hessenberg, inverse, etc.) so that these very trivial and simple operations will not require separate plug-ins. Of course they will be over-ridden if a plug-in is loaded.

Week 7 - Write and test the plug-in system modules, with nmatrix-lapack as the first plug-in.

I will write the NMatrix::Plugins class alongwith the 'use' function inside it for nmatrix. For nmatrix-lapack, I will finish writing the `load_methods` function.

Then I'll write tests and workflows in nmatrix that will test the plug-in system. This will involve treating nmatrix-lapack as a plug-in and calling functions from NMatrix that will test the functions that have been loaded into the NMatrix class from the plug-in.

Selective loading of functions will also be throughly tested from NMatrix. Such tests from outside the plug-in will ensure that the plug-in will work properly in the wild as well.

Week 8 & 9 - Write integration tests for ensuring that future changes in nmatrix dont break anything in its plug-ins. Exposing remaining CLAPACK/ATLAS functions.

In this week I will write integration tests (including the aforementioned rake tasks) to ensure that future changes in nmatrix dont break anything in the plug-in ecosystem.

Whatever CLAPACK and ATLAS functions have not already been exposed by nmatrix, but which are still deemed useful by mentors will be exposed and tested during this period.

Week 10 & 11- Write shell scripts for installation of nmatrix with certain plug-ins. Write guides and docs for future plug-in writers.

Write documentation for future plug-in writers and shell scripts to let users install whatever plug-ins they want in one shot (see the use case above). Also create a reference plug-in gem that will aid future plug-in writers in writing new plug-ins. There can also be a small command-line app which will generate the relevant files and folders and populate them with some code so that plug-in writers can quickly start working on plug-ins (similar to jeweler). For example, `nmatrix-plugin-create nmatrix_lapacke`

I'd like to keep these two weeks as a buffer period in the unfortunate event that something above goes wrong.

If time permits, I will work on exposing more of the LAPACK/ATLAS API through ruby, or fork the CLAPACK/ATLAS dependent plug-in and start creating a new one based on LAPACKE over openBLAS (which has many more linear algebra methods that ATLAS-CLAPACK).

Final review deliverables -> A brand new nmatrix gem without any external dependency or advanced math functionality. A plug-in system accompanying nmatrix along with the related shell scripts, documentation and plug-in templates.