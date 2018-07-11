--move notes/resources out of the doc and create just a contractor profile

## Interviewing technique
	- https://www.contractorcalculator.co.uk/common_interview_mistakes_contractors_make.aspx
	- telephone interviews
	- f2f interviews w/ technical test
		- https://www.dailycodingproblem.com/blog/how-to-solve-a-hard-programming-interview-question/
		- https://www.reddit.com/r/learnprogramming/comments/8dmxpm/whats_the_best_way_to_become_very_good_at/
	- google interviews
		- https://www.youtube.com/watch?v=XKu_SEDAykw
		- https://www.youtube.com/watch?v=IWvbPIYQPFM
		- https://www.youtube.com/watch?v=uQdy914JRKQ
## Technical tests
	- https://leetcode.com/
	- https://www.testdome.com/tests/c-sharp-online-test/18
	- https://devskiller.com/coding-tests-category/netc/
	- https://tests4geeks.com/c-sharp-online-test
	- http://www.techbeamers.com/csharp-programming-test-questions-classes/
	- https://www.toptal.com/c-sharp/interview-questions
	- http://www.hanselman.com/blog/WhatGreatNETDevelopersOughtToKnowMoreNETInterviewQuestions.aspx
	- https://stackoverflow.com/questions/3681642/c-sharp-coding-interview-preparation
	- https://stackoverflow.com/questions/2671457/looking-for-a-few-good-c-sharp-interview-problems
	- http://www.techbeamers.com/csharp-coding-interview-questions-developers/
	- https://app.codility.com/programmers/

## Contract analysis
	- Duration & Realistic Deliverables
		- What the main challenges to be solved - new features, refactor/efficiency, maintenance?
	- Identify team resources, structure, responsibilities, collaborations with externals
	- Identify team weekly dev process, tech stack & tooling
	- Identify personal KPI's being assessed

## Problem solving & algorithmics
	- https://www.dailycodingproblem.com/blog
	- https://www.shiftedup.com/2015/05/07/five-programming-problems-every-software-engineer-should-be-able-to-solve-in-less-than-1-hour
	- big O / little O algorithm analysis

## Development methods & practices
	- oo concepts
		- SOLID principles
			- dependency inversion
				- https://www.red-gate.com/simple-talk/dotnet/net-framework/asp-net-mvc-resolve-or-inject-thats-the-issue/
				- https://docs.microsoft.com/en-us/aspnet/mvc/overview/older-versions/hands-on-labs/aspnet-mvc-4-dependency-injection
	- IoC
		- interfaces vs. abstract classes
	- design patterns - https://en.wikipedia.org/wiki/Design_Patterns
		- understand patterns
			- creational
				- abstract factory, builder, factory, prototype, singleton
			- structural
				- composite, adapter, proxy, repository, facade
					- repository - https://www.infoworld.com/article/3107186/application-development/how-to-implement-the-repository-design-pattern-in-c.html
			- behavioural
				- specification, command
			- facade
			- CQRS
				- https://martinfowler.com/bliki/CQRS.html
	- documentation
		- Markdown
## Agile development
	- scrum
	- kanban
	- tdd
		- unit testing
		- integration testing
			- https://www.wiliam.com.au/wiliam-blog/integration-testing-in-net
	- agile methods
	- ci/cd dev workflow
		- demo workflow#
		- deployment
			- https://stackify.com/top-deployment-tools-2018/

## .NET development
	- C#
		- abstract class vs. interfaces
		- structs vs. classes
		- generics
		- type boxing/unboxing
		- async/await/Task/Task<T> (heating food in the oven, 'await completion of X()')
			- async void, async Task, async Task(T) cases (you can only await Task type)
			- https://michd.me/blog/using-async-in-c-sharp-part-1/
			- https://stackoverflow.com/questions/4844637/what-is-the-difference-between-concurrency-parallelism-and-asynchronous-methods
			- https://stackoverflow.com/questions/27265818/does-the-use-of-async-await-create-a-new-thread
			- http://blog.stephencleary.com/2013/11/there-is-no-thread.html
		- extension methods
		- delegate keyword
		- lambda expressions
		- iterators / return yield
		- null-coalescing operator
		- named / optional arguments - https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments

		- value/reference types
			- semantics: copied by value, copy by reference
			- the real distinction between reference and value types is the on that's built into their names: For value types, operations such as assignment and passing as arguments results in the object's value being copied. For reference types, such operations create an additional reference to the original object.
			- https://www.infoworld.com/article/3043992/application-development/a-deep-dive-value-and-reference-types-in-net.html
			- https://blogs.msdn.microsoft.com/ericlippert/2009/04/27/the-stack-is-an-implementation-detail-part-one/
		- passing parameters by value/reference
			- semantics: a copy of the parameter is passed, address of parameter is passed
		- type boxing/coercian
		- modifiers - public, protected, private, internal public, internal protected, sealed, virtual, override, new
			- https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords
			- https://softwareengineering.stackexchange.com/questions/245393/why-was-c-made-with-new-and-virtualoverride-keywords-unlike-java
			- https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/new-modifier
			- https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords
		- public double Calculate(Func<double, double>) - Func parameter

	- asp.net mvc
		- architecture
			- n-tier architecture
		- model binding
			- https://odetocode.com/Blogs/scott/archive/2009/04/27/6-tips-for-asp-net-mvc-model-binding.aspx
		- debugging / logging tools
			- http://www.hanselman.com/blog/ELMAHErrorLoggingModulesAndHandlersForASPNETAndMVCToo.aspx
			?- http://www.dotnetcurry.com/aspnet-mvc/1068/aspnet-mvc-exception-handling
		- user management
			- https://docs.microsoft.com/en-us/aspnet/mvc/overview/security/create-an-aspnet-mvc-5-web-app-with-email-confirmation-and-password-reset
	- asp.net core
		- architecture
			- n-tier architecture
			- onion architecture
			- microservices
				- https://www.youtube.com/watch?v=CZ3wIuvmHeM
			- https://www.youtube.com/watch?v=dC9vdQkU-xI
		- importance of await/async?
		- in-memory TestServer
	- asp.net core mvc
		- architecture
			- n-tier architecture
			- onion architecture
		- razor pages
			- https://weblogs.asp.net/scottgu/asp-net-mvc-3-razor-s-and-lt-text-gt-syntax
			- weblogs.asp.net/scottgu/archive/2010/07/02/introducing-razor.aspx
		- responsive design pattern / SPA
			- https://msdn.microsoft.com/en-gb/magazine/dn463786.aspx
	- web services - https://www.guru99.com/web-service-architecture.html
		- rest (REpresentational State Transfer) api
		- SOAP
	- entity framework
	- sql server
		- db schema versioning and migrations
			- https://surfingthecode.com/5-ways-to-manage-database-schema-changes-in-.net/
			- https://docs.microsoft.com/en-us/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/migrations-and-deployment-with-the-entity-framework-in-an-asp-net-mvc-application
			- flyway?
	- linq - Language INtegrated Querry
	- docker
	- VS.NET
		- Immediate Window

## Azure
	- web roles, worker roles, devops techniques for automation

## Javascript frameworks
	- react/redux
	- https://www.robinwieruch.de/essential-react-libraries-framework/#react-authentication-database

## Test tools
	- Soap UI
	- Postman

## Contractor profile
	- GitHub profile
	- LinkedIn profile