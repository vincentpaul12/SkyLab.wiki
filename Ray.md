## Output

The output directory for ray is stored in a zip file named `RayOutput_id.zip` 
* `id` refers to `tool_activity.id`

## Unsupported use-cases
+ .gz and bz2 files are not supported since compilation in p2c-tools script does not have `HAVE_LIBZ=y, HAVE_LIBBZ2=y`
   * refer to page 3 bottom part to address this problem: [Ray Manual](https://bioweb.pasteur.fr/docs/modules/Ray/2.3.1/InstructionManual.pdf)
+ using .conf is also not supported because it does not fit with the use-case abstraction
+ export.txt, qseq.txt are not supported because of lack of documentation on their use case
+ Checkpointing is skipped
+ Message routing is skipped
+ Hardware testing is skipped
+ Debugging is skipped