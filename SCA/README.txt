STATIC CODE ANALYSIS (SCA) FOLDER

This assignment uses PMD as an example for Java source code. The required scan log must be created by scanning the actual project. Do not create a fabricated log.

From the repository root, if Java source is located in src/main/java and PMD is installed:

  mkdir -p SCA
  pmd check -d src/main/java -R rulesets/java/quickstart.xml -f text > "SCA/Udawaththa_Dissanayakage_Gayantha_Chamith_Madhubhashana.txt" 2>&1

If your Java source folder differs, replace src/main/java with the actual path. Review the findings and then commit the log.

PMD documentation: https://pmd.github.io/pmd/pmd_userdocs_installation.html
