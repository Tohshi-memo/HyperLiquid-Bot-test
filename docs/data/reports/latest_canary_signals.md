# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-27T14:22:28.092754+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- risk_on_context: score `70.0` - Risk-on score is high; shorts need stricter confirmation.

## Class Returns

- 15m: commodity avg `0.0532` n `13`; crypto_alt avg `0.174` n `240`; crypto_major avg `0.1295` n `8`; equity avg `0.0477` n `206`; fx avg `-0.0068` n `6`; index avg `0.007` n `27`; metal avg `0.0036` n `21`; unknown avg `0.5746` n `1369`
- 1h: commodity avg `0.071` n `13`; crypto_alt avg `-0.1471` n `240`; crypto_major avg `-0.1578` n `8`; equity avg `-0.0288` n `206`; fx avg `-0.0213` n `6`; index avg `-0.0046` n `27`; metal avg `0.0049` n `21`; unknown avg `1.8804` n `1345`
- 4h: commodity avg `0.076` n `13`; crypto_alt avg `-0.2162` n `240`; crypto_major avg `-0.0992` n `8`; equity avg `-0.0491` n `206`; fx avg `-0.0137` n `6`; index avg `-0.0033` n `27`; metal avg `0.0112` n `21`; unknown avg `2.1896` n `1329`
- 24h: commodity avg `0.0253` n `13`; crypto_alt avg `0.0259` n `240`; crypto_major avg `0.023` n `8`; equity avg `0.4615` n `203`; fx avg `-0.0312` n `6`; index avg `0.0112` n `27`; metal avg `0.0536` n `21`; unknown avg `1.0894` n `1047`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.114`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.094`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0838`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0812`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0763`, n `668`, weak_sample_signal
