You can use prefix sums to calculate the sum of any contiguous subarray of a given array.
`
int n = nums.size();
vector<int> prefix_sum(n + 1,0);

for(int i = 1;i<= n;++i)
{
    prefix_sum[i]=prefix_sum[i-1] + nums[i-1];
}
`