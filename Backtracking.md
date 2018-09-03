## [078- Subsets](https://leetcode.com/problems/subsets/)

```csharp
public List<List<Integer>> subsets(int[] nums) 
{
    IList<IList<int>> output = new List<IList<int>>();

    Array.Sort(nums);
    List<int> chosen = new List<int>();
    SubsetHelper(nums, chosen, output, 0);

    return output;
}

private static void SubsetHelper(int[] nums, List<int> chosen, IList<IList<int>> output, int start)
{
    output.Add(new List<int>(chosen));

    for (int i = start; i < nums.Length; i++)
    {
        chosen.Add(nums[i]);
        SubsetHelper(nums, chosen, output, i + 1);
        chosen.RemoveAt(chosen.Count - 1);
    }
}
```

## [090-Subsets II (contains duplicates)](https://leetcode.com/problems/subsets-ii/)

```csharp
public List<List<Integer>> subsetsWithDup(int[] nums) 
{
    IList<IList<int>> output = new List<IList<int>>();
    Array.Sort(nums);

    SubsetHelper(nums, new List<int>(), output, 0);

    return output;
}

private static void SubsetHelper(int[] nums, IList<int> chosen, IList<IList<int>> output, int start)
{
    output.Add(new List<int>(chosen));

    for (int i = start; i < nums.Length; i++)
    {
        if (i > start && nums[i] == nums[i-1])
        {
            continue;
        }

        chosen.Add(nums[i]);
        SubsetHelper(nums, chosen, output, i + 1);
        chosen.RemoveAt(chosen.Count - 1);
    }
}
```

## [046-Permutations](https://leetcode.com/problems/permutations/)

```csharp
public List<List<Integer>> permute(int[] nums) 
{
    IList<IList<int>> output = new List<IList<int>>();

    List<int> chosen = new List<int>();
    PermuteHelper(nums, chosen, output);
    return output;
}

private static void PermuteHelper(int[] input, List<int> chosen, IList<IList<int>> output)
{
    if (input.Length == chosen.Count)
    {
        output.Add(new List<int>(chosen));
    }
    else
    {
        for (int i = 0; i < input.Length; i++)
        {
            if (chosen.Contains(input[i]))
            {
                continue;
            }

            chosen.Add(input[i]);
            PermuteHelper(input, chosen, output);
            chosen.RemoveAt(chosen.Count - 1);
        }
    }
}
```

## [047-Permutations II (contains duplicates)](https://leetcode.com/problems/permutations-ii/)

```csharp
public List<List<Integer>> permuteUnique(int[] nums) 
{
    IList<IList<int>> output = new List<IList<int>>();
    Array.Sort(nums);

    PermutationHelper(nums, new List<int>(), output, new bool[nums.Length]);

    return output;
}

private static void PermutationHelper(int[] nums, IList<int> chosen, 
                                      IList<IList<int>> output,
                                      bool[] used)
{
    if (chosen.Count == nums.Length)
    {
        output.Add(new List<int>(chosen));
    }
    else
    {
        for (int i = 0; i < nums.Length; i++)
        {
            if (used[i] || i > 0 && nums[i] == nums[i-1] && !used[i-1])
            {
                continue;
            }

            used[i] = true;
            chosen.Add(nums[i]);

            PermutationHelper(nums, chosen, output, used);

            used[i] = false;
            chosen.RemoveAt(chosen.Count - 1);
        }
    }
}
```

## [039-Combination Sum](https://leetcode.com/problems/combination-sum/)

```csharp
public List<List<Integer>> combinationSum(int[] nums, int target) 
{
    IList<IList<int>> output = new List<IList<int>>();

    if (candidates.Length > 0 && target > 0)
    {
        //List<int> source = new List<int>(candidates);
        Array.Sort(candidates);

        CombinationSumHelperI(output, new List<int>(), candidates, target, 0);
    }

    return output;
}

private static void CombinationSumHelperI(IList<IList<int>> output, 
                                          IList<int> chosen, 
                                          int[] nums, int remain, int start)
{
    if (remain < 0)
    {
        return;
    }
    else if(remain == 0)
    {
        output.Add( new List<int>(chosen));
    }
    else
    {
        for (int i = start; i < nums.Length; i++)
        {
            chosen.Add(nums[i]);
            CombinationSumHelperI(output, chosen, nums, remain - nums[i], i);
            chosen.RemoveAt(chosen.Count - 1);
        }
    }
}
```

## [040-Combination Sum II (contains duplicate)](https://leetcode.com/problems/combination-sum-ii/)

```csharp
public List<List<Integer>> combinationSum2(int[] nums, int target) 
{
    List<List<Integer>> list = new ArrayList<>();
    Arrays.sort(nums);
    backtrack(list, new ArrayList<>(), nums, target, 0);
    return list;
    
}

private void backtrack(List<List<Integer>> list, List<Integer> tempList, int [] nums, int remain, int start)
{
    if(remain < 0) return;
    else if(remain == 0) list.add(new ArrayList<>(tempList));
    else{
        for(int i = start; i < nums.length; i++){
            if(i > start && nums[i] == nums[i-1]) continue; // skip duplicates
            tempList.add(nums[i]);
            backtrack(list, tempList, nums, remain - nums[i], i + 1);
            tempList.remove(tempList.size() - 1); 
        }
    }
} 
```

## [131-Palindrome Partitioning](https://leetcode.com/problems/palindrome-partitioning/)

```csharp
public List<List<String>> partition(String s) 
{
    IList<IList<string>> output = new List<IList<string>>();

    List<string> path = new List<string>();
    dfs(0, s, path, output);

    return output;
}

private static void dfs(int index, string s, List<string> path, IList<IList<string>> output)
{
    if (index == s.Length)
    {
        output.Add(path.ToArray());
    }
    else
    {
        for (int i = index; i < s.Length; i++)
        {
            if (IsPalindrome(s, index, i))
            {
                path.Add(s.Substring(index, i - index + 1));
                dfs(i+1, s, path, output);
                path.RemoveAt(path.Count-1);
            }
        }
    }
}

private static bool IsPalindrome(string s, int low, int high)
{
    while (low < high)
    {
        if (s[low++] != s[high--])
        {
            return false;
        }
    }

    return true;
}
```