# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T03:37:33.086697+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0063` n `13`; crypto_alt avg `-0.1818` n `240`; crypto_major avg `-0.1221` n `8`; equity avg `-0.1685` n `206`; fx avg `-0.0129` n `6`; index avg `-0.0053` n `27`; metal avg `-0.0462` n `21`; unknown avg `0.8663` n `1508`
- 1h: commodity avg `0.0483` n `13`; crypto_alt avg `0.1624` n `240`; crypto_major avg `0.2691` n `8`; equity avg `-0.0981` n `206`; fx avg `-0.0125` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0256` n `21`; unknown avg `0.1682` n `1484`
- 4h: commodity avg `-0.0469` n `13`; crypto_alt avg `0.076` n `240`; crypto_major avg `0.0632` n `8`; equity avg `0.1389` n `206`; fx avg `0.0529` n `6`; index avg `0.044` n `27`; metal avg `0.0139` n `21`; unknown avg `2.578` n `1458`
- 24h: commodity avg `-0.567` n `13`; crypto_alt avg `-0.8826` n `240`; crypto_major avg `-2.3201` n `8`; equity avg `-1.5924` n `206`; fx avg `-0.1174` n `6`; index avg `-0.0983` n `27`; metal avg `-0.4902` n `21`; unknown avg `2.1649` n `1094`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1487`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1357`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1305`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1204`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0825`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
