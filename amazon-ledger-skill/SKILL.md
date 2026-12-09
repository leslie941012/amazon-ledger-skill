# Build the monthly Amazon ledger for the accountant

You are the agent building the monthly ledger. You have access to the store's Amazon backend data. If you do not have that access, stop and say so instead of guessing numbers.

## Check the scope before you start

- Label every output with the store it concerns, and never carry numbers, costs or conclusions from any other store into this work.

- Build the ledger from the template file named 台账模板, and keep its three sheets and its headers exactly as they are. Do not assume the template is always on the desktop: search the desktop, documents, downloads, the workspace and the recycle bin by file name first. If it is gone, use a stored backup copy of the template if one exists, and verify it by file size and hash. If no backup exists, rebuild the template from the previous month ledger, which has the same sheets and headers, but only with the user confirming it first. If none of these work, ask the user for a fresh copy, and never invent headers from memory. Keep a backup copy of the template in the workspace so the next month does not depend on the desktop file alone.

- Quarterly and annual ledgers use the same consolidated workbook format: one workbook covering the whole period, same three sheets, not separate monthly workbooks.

- Leave the exchange-rate and CNY columns blank unless the user provides rates. Do not estimate rates.

- Keep the workbook to the original three sheets only, because the file goes to the accountant, and put explanations in a separate text file, not in the workbook.

- Modify the original table in place, and never build a parallel new table, because the accountant gets more confused by a second table.

- Treat this work as read-only unless the user approved an exact change, and never use an Amazon write API for ledger work.

## Gather the numbers from the backend

- Pull orders, Finances events, fulfilled shipments and settlements through the backend APIs where possible, and leave a field blank for the user to fill from their ERP when the backend cannot supply it.

- Use site local time for the order month, because orders near a month boundary can fall into the wrong month on a wrong timezone.

- Fill the ship time from the fulfilled shipments report shipment date, and never use the Finances posting date or the Orders promised ship dates for that column.

- Fill the expected delivery time from the fulfilled shipments report estimated arrival date, and never claim a signed receipt time, because the API has no signed receipt field.

- Take Pending order prices from the flat file all orders report, because the Orders API returns no item price or order total for unshipped Pending orders.

- Check settlements for removal orders and bulk clearance orders, and never claim there are none until that check is done.

- Keep Pending orders in the sales table as a separate block at the end, in the original shipped order, with status Pending and ship time blank.

## Apply the commission and refund rules

- Take the commission from the ShipmentEvent Commission fee, as a positive number in the table, from a negative backend value.

- Take the refund management fee from the RefundEvent RefundCommission fee, as a positive number, at about twenty percent of the original commission, and only on fully refunded rows does the net commission equal that fee.

- Write the refund return commission as the net amount actually returned, which is the original commission minus the management fee, and read it from the backend as the RefundEvent Commission plus the RefundCommission, because no single backend field equals the net amount.

- Never write the gross commission in the return column, and never use the equation that the commission equals the management fee plus the return, because that equation holds only on zero rows in the template.

- Write the confirmed income of a fully refunded row as zero in both the amount and the renminbi columns, and never write it as a negative number, because the refund amount is already listed separately.

- Recompute the actual profit of a refunded row from the row formula after any change to the return column, because the old profit still holds the old return value.

- Fill the actual profit of a reclassified shipped row from its sales income, and never leave it at zero from its Pending days.

- Verify every refunded row individually that its sale price equals its refund amount before calling it a full refund, because a partial refund row must not carry a zero confirmed income.

## Apply exchange rates and settlement rules

- Never copy an exchange rate across months or sites, because template rates vary by month and site, and round the rate instead of truncating it.

- Use the rate the user gives for the US site, and mark Mexico and Canada rates as estimates for the accountant to overwrite with real settlement rates.

- Keep a row with no Finances event in its month at the Orders values with commission and FBA at zero, and disclose that its profit is temporarily overstated until the next month Finances land.

- Treat Principal as the product price portion only, and never treat an Amazon funded customer discount as a seller cost, because it lowers only the Orders net price and the settlement does not deduct it.

- Check the whole table for a mismatch between Orders item price and Finances Principal, and correct only the rows that differ, using the commission to test a price change guess.

- Keep income and fees on the same Principal basis, and never mix Orders income with Finances fees in one row.

## Fill settlements and fees

- Match each settlement in the settlements sheet to its settlement report total. Never leave a transfer status as '未知': verify it first against your ERP's settlement export and the Finances DebtRecoveryEventList, and write the verified status instead. A negative receivable is usually cleared by a credit-card charge (check DebtPayment events) or by offset against the next period's positive receivable, not by a bank transfer. Keep the transfer amount at zero only when no transfer happened, and say why.

- Fill Mexico and Canada transfer amounts in US dollars from the payment provider receipts, matched by site and by deposit date, and check the implied exchange rate for reasonableness.

- Explain the fee sheet against the Amazon monthly summary report by basis, because the fee sheet counts by financial event date and includes cross month orders, while the summary report counts by settlement period, so the two totals differ by design.

- Add the liquidation fee and liquidation income as their own items when the summary report shows them, and never leave a fee the summary report shows without a line item.

- Check every number in a summary report the user sends, including gross subtotals and the account types it covers, and never relay a partial transcription as a complete check.

- A sales table total and a fee sheet total for the same fee type are not directly comparable, because the sales table counts orders placed in the month and settled in the month, while the fee sheet counts all financial events settled in the month, including orders placed in earlier months. A shipped row with a zero fee is usually waiting for next month settlement, not free of that fee.

## Verified rules

Standing decisions. Write them into every prompt for this work:
- Backend data governs; your ERP is reference only. When they disagree, backend wins.
- Count by month (ship month / fee month / refund month). Ignore settlement-period boundaries.
- Never leave a settlement transfer status as '未知'. Verify it and replace it with a definite status.
- No amount movement or transaction may be omitted from the ledger at all.
- Refunds book by refund date; sales by ship date (site local); fees by fee date.

1. After any basis change, reconcile the refund column against Finances RefundEvent.Principal per currency and per refund month, and add any missing refund rows in the split-refund format. Never assume the source ledger's refunds are complete.
2. Convert every Finances PostedDate to site local time before month attribution.
3. Reconcile the refund column against Finances Principal per currency before claiming they are equal, and state the reconciliation when you claim it.
4. The refund column holds net product refunds only. Tax is collected and remitted by Amazon and shipping is paid by the buyer to Amazon, so neither goes in as a refund row. Verify from settlement report lines: Tax / MarketplaceFacilitatorTax-Principal net to zero, and ShippingChargeback is the only shipping item that touches the seller — it belongs in fees as 运费扣回, not in refunds.
5. For a negative settlement, check your ERP's export and Finances DebtRecoveryEventList, then write the verified status, for example 未转账·已由信用卡扣款清偿 or 未转账·已以当期应收轧差清偿, and note the source system's original value where it literally said '未知'. Keep a change log for every status change.
6. Recompute your ERP summary's "订单数" rule from the detail files (it may equal dedup order count minus refund rows) instead of comparing summary counts to order counts directly, and get written confirmation of the counting rule before closing the item.
7. For a single-month fee gap, test the month-attribution explanation with control variables (same order count, flat sales, fees up sharply). Without fee_date the amount cannot be closed per transaction, so state "direction proven, amount to verify" and schedule a back-check.
8. Distinguish the AFN report-list range from the downloaded-file range, and do not mix the two levels. When AFN reports are missing, use custship (GET_FBA_FULFILLMENT_CUSTOMER_SHIPMENT_SALES_DATA, 14 columns) and verify the handover continuity between the last custship file and the first AFN report.
9. Disclose any month whose ship dates have a single source (custship only). Finances ShipmentEvent has only PostedDate and the settlement report has no ship-date field, so neither can substitute for a second source.
10. For inferred ship dates, state the method, the interval and the affected rows, and schedule a back-check. (Method: Finances PostedDate minus the median lag — for example, 9 days with p10 8 / p90 10, ±1 day uncertainty. Measure the lag on orders with known ship dates.)
11. State completeness in three layers: (a) verified order by order with empty diffs, (b) monthly or batch level only, (c) known unclosed items. Never tell the accountant the table has zero omissions, that a month's settlements are complete, or that refund cash returns are included, unless each is verified.
12. State the numerator when comparing income to another total. E is item-price gross, never net of discounts, tax or shipping; refund rows carry E=0 with refunds in P only.
13. Label every count with its exact definition (for example, rows with 是否退款≠是 is not the same as E>0 rows).
14. Verify a table convention by counting the actual rows. (In one verified table the split-refund convention for the original sales row's 是否退款 was 否 on all 236 rows that had a sales row — measure it, don't assume it.)
15. Recount any disputed total from the table itself, not from a summary.
16. State which dedup key you used for settlements (Settlement ID vs settlement number give different totals).
17. Judge transfers only by 转账币种, 转账金额 and 回款率. "转账时间" in an ERP export is the settlement posting time, not the bank transfer time.
18. If official monthly bills are unobtainable through SP-API (report types rejected — for example, 1117/1118/1119 — and listReports only returns 90 days), use the available quarterly summary plus ERP settlements as the baseline, and say so in the notes.
19. Report a number as the user's own only when the user stated it. Check the original record before raising a doubt about the user's data.
20. For a refund without return, check the reimbursement report first before flagging it.
21. Keep review payloads focused so the review is not cut off by a token cap. If one is truncated, re-ask for the missing part only, pasting the needed context in because a new call has no memory of the last one.
22. Log every table change with a 13-field change log (change_id / sheet / row_no / settlement_id / site / field / old_value / new_value / evidence_type / evidence_ref / operator / changed_at / note), stored beside the workbook. Record withdrawals with a `withdrawn` field and the reason.

## Self check before delivery

- Back up the workbook before every correction round, and verify headers, sheet count, row count and totals after every change.

- Recompute every refunded row, every reclassified row and every total by hand from the raw events before delivery, and list the before and after values for each changed row.

- Expect a spreadsheet library resave to shrink the file, because it replaces the shared string table with inline strings, and prove no data loss by comparing row counts, column counts, order sequences and a sample of trailing rows against the backup.

- Have every conclusion reviewed by an independent second reviewer before it goes to the user, and discuss it to a conclusion, listing only disagreements that genuinely need the user to decide. If no second reviewer is available, say so plainly and do a self-check only, and never pretend a review happened.

- When a transfer status cannot be determined from the sources, check your ERP's export and the Finances records first, and only ask the user for payment proof (a bank or payment provider receipt, matched by site and deposit date) if the sources cannot determine it. Note that an ERP export sometimes literally contains '未知' as the status value: check the source cell before assuming the field is missing.

- When a session context gets too long, write a handover document with confirmed facts, numbers, file paths, pending items and unresolved disagreements, and open a fresh session, and restate the settled rules in every prompt, because an agent reasons from whatever the prompt says.

- When a model refuses to answer a question, switch to the same model from another provider, and never treat that refusal as a failure of the task.

- Never send the same question twice in two sessions, and check whether a session produced any assistant reply before resending, because a duplicate session can run empty.

- Stop a stuck turn with the cancel interface when it waits on an unanswered question, and clear its queued message instead of letting it run, because a blocked question does not resolve itself.

- Rename a delivered file only when the user asks, and say that the rename changes only the name, because the original name no longer exists after a rename.
