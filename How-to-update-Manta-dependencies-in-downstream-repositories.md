What is meant by downstream is all the repositories in which the working repository integrates. For example if we are working on ``manta-crypto`` , downstream would be ``manta-types``, ``manta-api``, ``pallet-manta-pay``, ``manta-runtime``.

# When you don't have a breaking change:

Merge downstream repositories cascadingly. Update dependencies using ``cargo udapte -p <dep>``, then merge, then move to the next repo.

### Practical example -> making a non breaking-change in manta-api:
1. Go to ``pallet-manta-pay`` and run:
   ``cargo update -p manta-api``
   Open PR, all CI checks should pass, merge
2. Go to manta-runtime and run:
   ``cargo update -p pallet-manta-pay``
   Open PR, all CI checks should pass, merge

As you can see you only run ``cargo update -p`` once in each repo. All indirect dependencies will be pulled automatically.

# When you have a breaking change:

1. Change all dependencies to point local paths and update code until everything compiles
2. Now you want to replicate this on CI. The ``check_integration_success`` script does that by cloning all downstream repositories on a branch of your choosing and building them.
3. Let’s call that branch the ``sync commit`` branch. We can push our local changes to such branches and update all ``Cargo.toml`` files to use those branches instead of the default (manta and calamari)
4. Once that is set up, you need to update the ``check_integration_success`` script, by changing the ``$BRANCH_STRING`` variable with the name of your sync branches. Make sure they are all with the same name.
5. Similar to the process when you have no breaking change you gotta move downstream repository by repository through your sync branches.
   * Revert the Cargo.toml file to its original state and run ``cargo update -p`` for the upstream dependency.
   * The ``check_integration_failure`` script will be failing.
   * The ``check_integration_success`` should be passing, as long as you changed the $BRANCH_STRING variable to use your sync branches. 
   * Once you see green, you can merge and move to the next repo.
   
