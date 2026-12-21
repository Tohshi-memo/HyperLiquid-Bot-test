# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T08:52:29.290825+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.0648` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0433` n `13`; crypto_alt avg `-0.1481` n `240`; crypto_major avg `-0.2157` n `8`; equity avg `0.0564` n `170`; fx avg `0.0129` n `6`; index avg `0.014` n `27`; metal avg `0.0173` n `21`; unknown avg `0.0253` n `1269`
- 1h: commodity avg `-0.0303` n `13`; crypto_alt avg `-0.4705` n `240`; crypto_major avg `-1.0602` n `8`; equity avg `-0.0716` n `170`; fx avg `-0.0106` n `6`; index avg `0.0046` n `27`; metal avg `-0.1309` n `21`; unknown avg `0.1951` n `1049`
- 4h: commodity avg `-0.3102` n `13`; crypto_alt avg `-0.9036` n `240`; crypto_major avg `-0.8612` n `8`; equity avg `0.1618` n `170`; fx avg `-0.0109` n `6`; index avg `0.0085` n `27`; metal avg `-0.3209` n `21`; unknown avg `0.1692` n `1031`
- 24h: commodity avg `-0.2035` n `13`; crypto_alt avg `-2.7415` n `240`; crypto_major avg `-2.1499` n `8`; equity avg `1.1007` n `170`; fx avg `-0.1463` n `6`; index avg `0.0871` n `27`; metal avg `-0.0691` n `21`; unknown avg `1.0631` n `887`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1152`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0679`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0673`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.064`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0548`, n `668`, weak_sample_signal
