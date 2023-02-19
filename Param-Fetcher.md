# Création d'un nouveau type de paramètre

1. In the file `src/Enum/QueryParamType.php`, add the new type.
2. Then in the file `src/OptionsResolver/ApiOptionsResolver.php`, in the method `setOptionType`, add the new type.
3. Finally, add the corresponding method (`set<type>Type`) containing the process to check, validate and normalize the parameter.