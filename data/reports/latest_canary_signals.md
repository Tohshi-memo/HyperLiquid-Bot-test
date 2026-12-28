# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-28T00:03:16.833784+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.
- 4h_index_leads_crypto: score `1.4798` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0633` n `13`; crypto_alt avg `-0.1112` n `240`; crypto_major avg `-0.1754` n `8`; equity avg `-0.1012` n `206`; fx avg `0.0338` n `6`; index avg `-0.0275` n `27`; metal avg `-0.1136` n `21`; unknown avg `0.4791` n `1331`
- 1h: commodity avg `-0.1387` n `13`; crypto_alt avg `-0.311` n `240`; crypto_major avg `-0.4193` n `8`; equity avg `-0.3086` n `206`; fx avg `0.0237` n `6`; index avg `-0.0718` n `27`; metal avg `-0.2323` n `21`; unknown avg `0.2657` n `1331`
- 4h: commodity avg `-0.4224` n `13`; crypto_alt avg `-1.5968` n `240`; crypto_major avg `-1.5609` n `8`; equity avg `-0.3786` n `206`; fx avg `0.0234` n `6`; index avg `-0.0811` n `27`; metal avg `-0.3666` n `21`; unknown avg `3.5459` n `1205`
- 24h: commodity avg `-0.4772` n `13`; crypto_alt avg `-1.331` n `240`; crypto_major avg `-0.7243` n `8`; equity avg `-0.2139` n `206`; fx avg `0.0356` n `6`; index avg `-0.0587` n `27`; metal avg `-0.1833` n `21`; unknown avg `172.4899` n `1003`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1318`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1268`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1007`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0974`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0918`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0852`, n `668`, weak_sample_signal
