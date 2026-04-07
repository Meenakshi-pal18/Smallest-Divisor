# Smallest-Divisor
class Solution {
public:
bool start(vector<int>&nums,int d,int threshold){
    int sum=0;
    int n=nums.size();
    for(int i=0;i<n;i++){
        int total=(nums[i]+d-1)/d;
        sum=sum+total;
    }
    return sum<=threshold;
}
    int smallestDivisor(vector<int>& nums, int threshold) {
        int low=1;
        int high=*max_element(nums.begin(),nums.end());
        while(low<=high){
            int mid=(low+high)/2;
            if(start(nums,mid,threshold)){
                high=mid-1;
            }
            else{
                low=mid+1;
            }
        }
        return low;
    }
};
