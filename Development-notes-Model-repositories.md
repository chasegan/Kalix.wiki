I’m inspired by Rust’s proactiveness in shipping with a highly capable package manager, "Cargo". Cargo undermines the development of alternative package managers by (1) shipping out of the box, (2) being a nice and mature experience, (3) doing enough. 

I would like to take this idea and apply it to the question of model repositories for Kalix models. Kalix should ship with a solid but basic solution, and maybe nobody really needs anything more complex than that.

Where to start?

- Eunomia does some things well.
    - Runs have GUIDs
    - The concept of preparing a run, and then “Save” to lock it down forever
    - A local library and a remote backup
    - Keep the model and inputs, but don’t hold results in the backup (generally)
    - Include a batch file, to remove any ambiguity about how the model was run
    - 
- How we can improve on Eunomia.
    - There’s no diff
    - There’s no merging
    - I probably ended up with too many identifiers (there’s the date, GUID, model file name, and then description often includes a scenario number)

- https://git-scm.com/book/en/v2/Appendix-B:-Embedding-Git-in-your-Applications-Libgit2