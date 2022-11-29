```


func Api_select_sum_year(school_id, year, start_date, end_date interface{}, group_by, order_by string) []gorose.Data {
	db := tuuz.Db().Table(Table)
	db.Fields(`
	school_id,
	year,
	class_id,
	parent_num,
	student_num,

	count( 0 ) AS count,
	ROUND( ( SUM( daily_student_num ) + SUM( weekly_student_num )* 7 + SUM( monthy_student_num ) * 30 ) / SUM( student_num ), 3 ) AS student_ratio,
	ROUND( ( SUM( daily_parent_num ) + SUM( weekly_parent_num )* 7 + SUM( monthy_parent_num ) * 30 ) / SUM( parent_num ), 3 ) AS parent_ratio,
	ROUND( ( SUM( daily_parent_num ) + SUM( weekly_parent_num )* 7 + SUM( monthy_parent_num ) * 30 ) / SUM( student_num ), 3 ) AS parent_student_ratio,
	ROUND( SUM( daily_parent_num ) / SUM( student_num ), 3 ) AS daily_parent_ratio,
	ROUND( SUM( weekly_parent_num ) / SUM( student_num )* 7, 3 ) AS weekly_parent_ratio,
	ROUND( SUM( monthy_parent_num ) / SUM( student_num )* 30, 3 ) AS monthy_parent_ratio,
	SUM( complete_student ) AS complete_student,
	SUM( complete_parent ) AS complete_parent,
	SUM( complete_family ) AS complete_family,
	SUM( daily_student_num ) AS daily_student_num,
	SUM( weekly_student_num ) AS weekly_student_num,
	SUM( monthy_student_num ) AS monthy_student_num,
	SUM( daily_parent_num ) AS daily_parent_num,
	SUM( weekly_parent_num ) AS weekly_parent_num,
	SUM( monthy_parent_num ) AS monthy_parent_num 
`)
	if school_id != nil {
		db.Where("school_id", school_id)
	}
	if year != nil {
		db.Where("year", year)
	}
	db.Where("date", ">=", start_date)
	db.Where("date", "<", end_date)
	db.Group(group_by)
	db.Order(order_by)
	sql, args, _ := db.BuildSql("select")
	dd := tuuz.Db().SubQuery(sql, "a ,(SELECT @rank := 0) b", args)
	dd.Fields(`*,@rank :=@rank+1 as rank_index`)
	ret, err := dd.Get()
	if err != nil {
		Log.Dbrr(err, tuuz.FUNCTION_ALL())
		return nil
	} else {
		return ret
	}
}

```