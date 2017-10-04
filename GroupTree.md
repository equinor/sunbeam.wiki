Expose GroupTree object to Eclipse state

Example 1:
```python
for group in es.schedule.groups(timestep = 2):
    for child in group.children:
        print('%s:    %s' % (group.name, child.name))
```

Example 2:
```python
group = es.schedule.group(timestep = 2 )['PROD']
print(group.parent.name)
```

Example 3:
```python
group = es.schedule.group()['MANI-B1']
parent_group=group.parent
print(parent_group.timestep)
print(parent_group.name)
```

Default value of timestep in example 3 is `timestep = 0` when not spesified