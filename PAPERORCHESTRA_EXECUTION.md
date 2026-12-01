# Run the official PaperOrchestra handoff

The bundle was prepared against upstream commit d9bae997e793a015ed38bb1605be9eb58c00284f. The actual model run requires an authorized provider setup. The documented default configuration uses Gemini or Vertex AI and the repository’s Semantic Scholar integration. Keep credentials in your local environment or the repository’s ignored .env file. Never include credentials in the input bundle.

1. Install Python 3.11 (or create a Python 3.11 Conda environment), install the repository's requirements, and have LaTeX available if compiling the PDF.
2. Clone https://github.com/google-research/paper-orchestra. Configure the provider credentials using its README. Use an authorized API billing setup. Review the exact model name available to your account.
3. Extract this handoff ZIP. From the official repository root, use this command in PowerShell, substituting the path to the extracted directory:

```powershell
$handoff = 'C:\path\to\PaperOrchestra_Kidney_Study_Handoff'
python paper_writing_cli.py --raw_materials_dir "$handoff\raw_materials" --latex_template_dir "$handoff\latex_template" --idea_filename idea.txt --experimental_log_filename experimental_log.txt --output_dir "$handoff\draft_output"
```

Use a new output directory rather than pointing at either input directory. Leave the plotting switch off so the checked Figure 1 is available as supplied. The raw directory contains aggregate evidence only. This launch does not submit anything to a publisher.
