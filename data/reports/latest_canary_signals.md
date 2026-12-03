# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T05:07:33.518797+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.094` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.0008` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0231` n `13`; crypto_alt avg `-0.1329` n `240`; crypto_major avg `-0.2217` n `8`; equity avg `-0.1113` n `168`; fx avg `0.0224` n `6`; index avg `-0.0101` n `27`; metal avg `-0.0378` n `21`; unknown avg `-0.0103` n `1245`
- 1h: commodity avg `-0.0264` n `13`; crypto_alt avg `-0.6453` n `240`; crypto_major avg `-1.0299` n `8`; equity avg `-0.1514` n `168`; fx avg `0.0102` n `6`; index avg `-0.0291` n `27`; metal avg `-0.1164` n `21`; unknown avg `0.6019` n `1233`
- 4h: commodity avg `-0.1608` n `13`; crypto_alt avg `0.1053` n `240`; crypto_major avg `-0.682` n `8`; equity avg `1.412` n `168`; fx avg `-0.0934` n `6`; index avg `0.1578` n `27`; metal avg `0.3179` n `21`; unknown avg `163.5665` n `1225`
- 24h: commodity avg `-0.1014` n `13`; crypto_alt avg `-0.502` n `240`; crypto_major avg `-2.5104` n `8`; equity avg `2.6875` n `168`; fx avg `-0.1772` n `6`; index avg `0.2138` n `27`; metal avg `0.9291` n `21`; unknown avg `235.7153` n `968`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1195`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0644`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0623`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0584`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.05`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0477`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0471`, n `668`, weak_sample_signal
