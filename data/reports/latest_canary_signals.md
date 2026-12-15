# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T02:07:33.746700+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1895` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0934` n `13`; crypto_alt avg `0.0105` n `240`; crypto_major avg `0.1827` n `8`; equity avg `-0.0348` n `169`; fx avg `-0.026` n `6`; index avg `-0.0059` n `27`; metal avg `0.0042` n `21`; unknown avg `0.8329` n `1263`
- 1h: commodity avg `0.013` n `13`; crypto_alt avg `0.1232` n `240`; crypto_major avg `0.3813` n `8`; equity avg `-0.248` n `169`; fx avg `0.0241` n `6`; index avg `-0.0593` n `27`; metal avg `-0.0005` n `21`; unknown avg `0.0172` n `1265`
- 4h: commodity avg `-0.1025` n `13`; crypto_alt avg `-1.3755` n `240`; crypto_major avg `-1.3007` n `8`; equity avg `-0.5811` n `169`; fx avg `0.0725` n `6`; index avg `-0.1112` n `27`; metal avg `0.0295` n `21`; unknown avg `282.1228` n `1247`
- 24h: commodity avg `-0.3824` n `13`; crypto_alt avg `-3.4329` n `240`; crypto_major avg `-2.4519` n `8`; equity avg `-1.6303` n `169`; fx avg `0.0293` n `6`; index avg `-0.2326` n `27`; metal avg `-0.5511` n `21`; unknown avg `252.8245` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1704`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1463`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.122`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1219`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1133`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1047`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
