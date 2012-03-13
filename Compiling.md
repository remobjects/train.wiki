Get Oxygene. There's a free cmdline installer or optionally a trial at: 
[RemObjects.com/trials#oxygene](http://www.remobjects.com/trials.aspx#oxygene).

clone the repository, do a `git submodule update --init` to get the "script" repository. 

**Script\Source\RemObjects.Script\Properties\AssemblyInfo.pas** has a [assembly: AssemblyKeyName('RemObjectsSoftware')], comment that out (or create & install a "RemObjectsSoftware" key). Compile in Visual Studio by opening **Builder.sln** and building it. The resulting output files are in **Builder\bin\Debug\TrainRunner.exe**.