**_[Framework Fiscal Domain](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Framework-of-the-fiscal-domain)_**
_Please read the karate UI documentation on [github](https://github.com/karatelabs/karate/tree/master/karate-core) before delving into our technical uses._

**SmokeTests**
Karate UI has seen its first implementation with the use of smoketesting for the fiscal applications.
Its focus is on core functionality like creating, opening, deleting aangiftes, but also printing and sending aangiftes to the tax authorities.

Below is a list of the sets of tests that are available as smoketests for the fiscal products:

[Open prerelease aangiftes  tests](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Open-prerelease-aangiftes--tests)
[Open aangiftes tests](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Open-aangiftes-tests)
[Delete aangiftes tests](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Delete-aangiftes-tests)
[Convert aangiftes tests](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Convert-aangiftes-tests)
[Create aangiftes tests](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Create-aangiftes-tests)
[IB functionality tests](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/IB-functionality-tests)

**E2E Persona**
[Persona E2E tests](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Persona-E2E-tests)

Smoketest and persona tests are executed under a sub-tenant of the account of boazvanhaaften@reedxs.nl/boaz.vanhaaften@nextens.nl except for Open prerelease aangiftes. This is because those tests need existing data. For more info go to [Open prerelease aangiftes  tests](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Open-prerelease-aangiftes--tests)

**Code tricks**
Below is a list of code tricks we use for the fiscal application to ensure succes with our scripts, without lowering our coverage:
[Passing arguments for variable input](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Passing-arguments-for-variable-input)
[Datefields from KnockoutJS](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Datefields-from-KnockoutJS)
[Dynamic scenarios](/Test-automation-Framework/Karate-in-use-at-Nextens/Karate-UI-in-practice:-team-Fiscal/Dynamic-scenarios)