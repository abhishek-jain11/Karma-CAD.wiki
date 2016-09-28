Welcome to the Karma-CAD wiki!

#Setting up JSDAI Library (JAVA) in eclipse 
* Download JSDAI-Core jar files.(http://www.jsdai.net/download) 
* Download Xim-Library
* Create an eclipse project and add the following jars to build path:
** jsdai-core/out/jsdai_runtime.jar
** XIM-libRARY/jsdai_xim_full.jar

#Setting up StepCode(C++) Library
* Clone the Stepcode library from github using
<pre> 
git clone https://github.com/stepcode/stepcode.git stepcode
</pre>
* Create a build directory in the downloaded stepcode folder
<pre>
cd stepcode; mkdir build; cd build
</pre>
* Cmake for the stepcode library to build express schema having automotive_design(ap214e3)
<pre>
cmake .. -DSC_BUILD_SCHEMAS=ap214e3
</pre>
* Make to build the library files.
make -j4
* To build the sample test for reading and writing the input step file p21_read_sdai_<schema_name>. The built program can be found at build/bin/
<pre>
make p21read_sdai_ap214e3
</pre>