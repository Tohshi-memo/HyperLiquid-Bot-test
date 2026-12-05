# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T21:07:21.777171+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.29` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0015` n `13`; crypto_alt avg `0.1109` n `240`; crypto_major avg `0.1663` n `8`; equity avg `0.0126` n `169`; fx avg `0.0008` n `6`; index avg `0.0002` n `27`; metal avg `0.0121` n `21`; unknown avg `0.1317` n `1233`
- 1h: commodity avg `0.0017` n `13`; crypto_alt avg `-0.1171` n `240`; crypto_major avg `-0.2828` n `8`; equity avg `-0.1421` n `169`; fx avg `0.0021` n `6`; index avg `-0.0139` n `27`; metal avg `0.0141` n `21`; unknown avg `-0.0345` n `1221`
- 4h: commodity avg `0.0091` n `13`; crypto_alt avg `0.6115` n `240`; crypto_major avg `0.8911` n `8`; equity avg `0.2285` n `169`; fx avg `0.0` n `6`; index avg `0.0056` n `27`; metal avg `0.0174` n `21`; unknown avg `68.0182` n `1159`
- 24h: commodity avg `-0.1115` n `13`; crypto_alt avg `-8.8066` n `240`; crypto_major avg `-9.2229` n `8`; equity avg `-0.8892` n `169`; fx avg `-0.0046` n `6`; index avg `-0.1107` n `27`; metal avg `-0.0532` n `21`; unknown avg `256.3325` n `1022`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1016`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0756`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0739`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0668`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0611`, n `668`, weak_sample_signal
