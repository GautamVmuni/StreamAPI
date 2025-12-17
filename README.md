# StreamAPI




public class MainClass {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

		Employee emp1 = new Employee("Vidhya", "UI/UX", "Female", 300000);
		Employee emp2 = new Employee("Prince", "Developer", "Male", 50000);
		Employee emp3 = new Employee("Harshu", "DevOps", "Female", 70000);
		Employee emp4 = new Employee("Nandu", "BA", "Female", 80000);
		Employee emp5 = new Employee("Sahil", "BA", "Male", 120000);
		Employee emp6 = new Employee("Divensh", "Developer", "Male", 40000);
		Employee emp7 = new Employee("Priyanka", "Tester", "Female", 30000);
		Employee emp8 = new Employee("Mayur", "Tester", "Male", 25000);
		Employee emp9 = new Employee("Sushant", "Developer", "Male", 55000);
		Employee emp10 = new Employee("Subhra", "Developer", "Female", 35000);
		
		List<Employee> empList = new ArrayList<>();
		empList.add(emp1);
		empList.add(emp2);
		empList.add(emp3);
		empList.add(emp4);
		empList.add(emp5);
		empList.add(emp6);
		empList.add(emp7);
		empList.add(emp8);
		empList.add(emp9);
		empList.add(emp10);
		
		Map<String, List<Integer>> map = new HashMap<>();
		map.put("Developer", Arrays.asList(10000, 100000, 15000));
		map.put("Tester", Arrays.asList(8000, 120000, 23000));
		map.put("BA", Arrays.asList(80000, 120080, 235000));
		map.put("DevOps", Arrays.asList(40000, 128000, 25800));
		
		List<String> strList = new ArrayList<>();
		strList.add("Hello ");
		strList.add("Hello ");
		strList.add("How are you? ");
		strList.add("I am good, what about you? ");
		strList.add("I am good too, let's hangout together ");
		strList.add("Yeah, thats sound fentastic ");
		strList.add("Hmmmmm ");
		strList.add("Hmmmmm ");
		
		List<Person> personList = new ArrayList<>();
		personList.add(new Person("Gautam", 23));
		personList.add(new Person("Divensh", 25));
		personList.add(new Person("Subhra", 23));
		personList.add(new Person("Prince", 23));
		personList.add(new Person("Sushant", 23));
		personList.add(new Person("Harshu", 24));
		

		
		
		
	
		System.out.println("1. Group employees by Department >>> " + MainClass.groupByDepartmentAndGender(empList));
		System.out.println("2. Average salary by Department >>> " + MainClass.avgSalaryByDept(empList));
		System.out.println("3. Flatten Map >>> " + MainClass.flattenMap(map));
		System.out.println("4. Character frequency count >>> " + MainClass.charFrequency(strList));
		System.out.println("5. Remove duplicate >>> " + MainClass.dedupIgnoreCase(strList));
		System.out.println("6. Sorted by age and name >>> " + MainClass.sortByAgeThenName(personList));
		System.out.println("7. Max salary by dep >>> " + MainClass.maxSalaryByDep(empList));
		System.out.println("9. Anagram >>> " + MainClass.isAnagram("eye", "eye"));
		System.out.println("10. Fibonaci >>> " + MainClass.fibonaci10());
		
		
	}
	
	// 1. Group Employees by department and then by gender
	public static Map<String, Map<String, List<String>>> groupByDepartmentAndGender(List<Employee> emp) {

		return emp.stream()
				.collect(Collectors.groupingBy(Employee::getDepartment, Collectors.groupingBy(Employee::getGender, Collectors.mapping(employee -> employee.getName() + " "+ employee.getSalary(), Collectors.toList()))));
	}
	
	
	// 2. Average Salary by the department
	public static Map<String, Double> avgSalaryByDept(List<Employee> emp) {

		return emp.stream()
				.collect(Collectors.groupingBy(Employee::getDepartment, Collectors.averagingDouble(Employee::getSalary)));
	}
	
	// 3. Flat Map<String, List<Integer>> to List<Integer>
	public static List<Integer> flattenMap(Map<String, List<Integer>> map) {
		return map.values().stream().flatMap(Collection::stream).collect(Collectors.toList());
	}
	
	// 4. Character frequency across all words
	public static Map<Character, Long> charFrequency(List<String> words) {

		return words.stream().flatMapToInt(String::chars).mapToObj(c -> (char) c)
				.collect(Collectors.groupingBy(c -> c, Collectors.counting()));
	}
	
	// 5. Remove duplicate String ignoring case, keep first
	public static List<String> dedupIgnoreCase(List<String> words){
		
		Set<String> seen = new HashSet<>();
		return words.stream().filter( w -> seen.add(w.toLowerCase())).collect(Collectors.toList());
	}
	
	// 6. Sort person by age, then name
	public static List<String> sortByAgeThenName(List<Person> people){
		return people.stream().sorted(Comparator.comparing(Person::getAge).thenComparing(Person::getName)).map(person -> person.getName() + "," + person.getAge()).collect(Collectors.toList());
	}
	
	// 7. Max Salary by department
	public static Map<String, Object> maxSalaryByDep(List<Employee> emp){
		return emp.stream().collect(Collectors.groupingBy(Employee::getDepartment, Collectors.collectingAndThen(Collectors.maxBy(Comparator.comparing(Employee::getSalary)), employee -> employee.map(emp1 -> "Name : " + emp1.getName() + " Salary : " + emp1.getSalary()))));
		
	}
	
	// 8. Most recent date
	public static Optional<Date> mostRecent(List<Date> dates){
		return dates.stream().max(Date::compareTo);
	}
	
	// 9. Check if two strings are anagrams
	public static boolean isAnagram(String str1, String str2) {
		return Arrays.equals(str1.toLowerCase().chars().sorted().toArray(), str2.toLowerCase().chars().sorted().toArray());
	}
	
	// 10. First 10 Fibonacci numbers 
	public static List<Integer> fibonaci10(){
		return Stream.iterate(new int[] {0, 1}, arr -> new int[]{arr[1], arr[0]+arr[1]}).limit(10).map(arr -> arr[0]).collect(Collectors.toList());
	}
	
	
	// 11. Partition primes and non-primes
	public static Map<Boolean, List<Integer>> partitionPrimes(List<Integer> nums){
		return nums.stream().collect(Collectors.partitioningBy(n -> n > 1 && IntStream.rangeClosed(2, (int)Math.sqrt(n)).noneMatch(i -> n % i == 0)));
	}
	
	// 12. Extract present Optionals 
	public static List<String> extractPresent(List<Optional<String>> optionalList){
		return optionalList.stream().filter(Optional::isPresent).map(Optional::get).collect(Collectors.toList());
	}
	
	// 13. Word length to list of words 
	public static Map<Integer, List<String>> wordsByLength(List<String> words){
		return words.stream().collect(Collectors.groupingBy(String::length));
	}
	
	// 14. Sum from comma-separated numbers
	public static int sumFromCSV(String csv) {
		return Arrays.stream(csv.split(",")).mapToInt(Integer::parseInt).sum();
	}
	
	//  15. Total Spend per customer
	public static Map<String, Double> totalPerCustomer(List<Transaction> txns){
		return txns.stream().collect(Collectors.groupingBy(Transaction::getCustomerId, Collectors.summingDouble(Transaction::getAmount)));
	}
	
	// 16. Frequency of digits
	public static Map<Character, Long> digitFrequency(List<Integer> nums){
		return nums.stream().flatMap(n -> String.valueOf(n).chars().mapToObj(c -> (char) c)).filter(Character::isDigit).collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
	}
	
	// 17. Top 3 most frequent substring of length 3
	public static List<Map.Entry<String, Long>> top3Substring(List<String> words) {
		return words.stream().flatMap(w -> IntStream.range(0, w.length() - 2).mapToObj(i -> w.substring(i, i + 3)))
				.collect(Collectors.groupingBy(Function.identity(), Collectors.counting())).entrySet().stream()
				.sorted(Map.Entry.<String, Long>comparingByValue().reversed()).limit(3).collect(Collectors.toList());
	}
	
	// 18. Custom collector to get last N elements
	public static <T> Collector<T, ?, List<T>> lastN(int n) {
		return Collector.of(ArrayDeque::new, (acc, t) -> {
			if (acc.size() == n)
				acc.poll();
			acc.offer(t);
		}, (left, right) -> {
			while (right.size() + left.size() > n)
				left.poll();
			left.addAll(right);
			return left;
		}, ArrayList::new);
	}
	
	// 19. Longest pailndrome
	public static Optional<String> longestPail(List<String> words) {
		return words.stream().filter(w -> w.equalsIgnoreCase(new StringBuilder(w).reverse().toString()))
				.max(Comparator.comparingInt(String::length));
	}
	
	// 20. Vowel count per word
	public static Map<String, Long> vowelsPerWord(List<String> wordds) {
		return wordds.stream().collect(Collectors.toMap(Function.identity(),
				w -> w.toLowerCase().chars().filter(c -> "aeiou".indexOf(c) >= 0).count()));
	}
	
	
}


