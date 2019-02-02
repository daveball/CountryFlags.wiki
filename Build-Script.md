You will need to add the following to your build script.
Add the following   XML to the build.xml file in the root of your project. it should be placed after the line   <import file="nbproject/build-impl.xml"/>

<!--  Add the  following    script to your Build.xml  file -->
<!--  the data directory should relate to where your data directory is located -->

    <property name="src.dir"   value="src"/> 
    
     <property name="data.dir"   value="${src.dir}/data"/>
     
     
 <property name="dist.dir" value="dist"/> 
    <property name="data.dist.dir" value="${dist.dir}/data"/>
 
<target name="-post-clean">
   
   <mkdir dir="${data.dist.dir}"/>
   <copy todir="${data.dist.dir}" >  
    <fileset dir="${data.dir}" includes="**"/>  
</copy> 
</target>       
